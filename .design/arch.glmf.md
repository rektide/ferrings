# ferrings: the io_uring runtime for Node — the final synthesis

This is the composed architecture document for ferrings. It synthesizes the
three round-two cross-syntheses ([`arch.glm2.md`](./arch.glm2.md),
[`arch.gpt2.md`](./arch.gpt2.md), [`arch.opus2.md`](./arch.opus2.md)), which
in turn synthesize the three round-one apexes ([`arch.glm.md`](./arch.glm.md),
[`arch.gpt.md`](./arch.gpt.md), [`arch.opus.md`](./arch.opus.md)). Those six
docs were reviewed together in [`arch-review.glm2.md`](./arch-review.glm2.md);
this doc is what that review said to build.

Everything in `.design/` is advisory, this document included. The code, the
kernel, and measurement are the only authorities. This doc earns its place by
being **the decisive statement of the convergent architecture**: it resolves
the one remaining architectural tension (the recycle back-channel), adopts each
predecessor's strongest concrete artifact, and presents the result as *the*
architecture rather than as a comparison.

The striking fact across the whole corpus is **convergence**: the three
round-two docs, written independently after reviewing each other's round-one
work, land on the same spine. The v1 mechanism disputes — stream primitives,
zero-copy posture, finalizer mechanics, flavor/executor orthogonality,
cancellation — are all resolved in the same direction by all three. That
convergence is treated here as settled. What remains is measurement-gated, not
architectural.

## Thesis

> ferrings is a **domain-blind, ring-count-aware io_uring runtime for Node**.
> A process-scoped Runtime owns resource ledgers, five ring flavors, executors,
> a request-id-correlated Completion Bus, and a `BufferLease` contract with
> explicit pressure policy and cancellation as a day-one registry property.
> Domains — net, fs, and later timer/poll/sync/process/device — plug in via a
> `Domain` trait and never name a ring, thread, flavor, or executor. JS
> observes completions through four handle shapes over the one Bus. The surface
> aim is **transparent acceleration with uniform fallback**: API-identical to
> `node:fs`/`node:net`, io_uring-backed where an opcode wins, syscall-backed
> where it does not, proven by conformance — never by silent monkey-patching.

## Ground truth from the code

The boldness below stands on facts verified in the current tree. Each fact has
a consequence the architecture must honor.

| Fact | Anchor | Consequence |
|---|---|---|
| The package is a NAPI layer plus a native monolith. | [`src/lib.rs`](../src/lib.rs), [`src/uring.rs`](../src/uring.rs) | The first work is extraction — but extraction targets a *runtime*, not a prettier monolith. |
| Topology is one server → one worker thread → one ring. | `start_server` ([uring.rs:2327](../src/uring.rs#L2327)), `start_tcp_server` ([uring.rs:2607](../src/uring.rs#L2607)) | Ring, domain, worker, and thread are fused today; the destination keeps them independent. |
| Plain rings use `IoUring::new`; **ZCRX already ships the modern flavor**. | `IoUring::new` ([uring.rs:3029](../src/uring.rs#L3029)), `build_zcrx_ring` ([uring.rs:2153](../src/uring.rs#L2153)) | `single_issuer` + `defer_taskrun` is not research — it is production on one path. Generalize it. |
| The blocking driver waits with `submit_with_args(1, 100ms)`. | `wait_for_completions` ([uring.rs:6171](../src/uring.rs#L6171)) | Driver behavior is a first-class performance axis, not a helper detail. |
| `BGID = 7` and op tags are hardcoded constants. | [`BGID`](../src/uring.rs#L30), `OP_ACCEPT..OP_COMMAND` ([uring.rs:31](../src/uring.rs#L31)) | Any second ring or domain needs allocators, not more constants. |
| `user_data` is already `(op << 56) \| token`. | `pack_user_data` ([uring.rs:6191](../src/uring.rs#L6191)) | Request ids, connection ids, cancel ids, and stream ids all fit the same triad — the universal correlation model. |
| Recv copies pbuf bytes into a fresh `Vec` before JS sees them. | `consume_recv` ([uring.rs:1706](../src/uring.rs#L1706)), `Buffer::from` ([uring.rs:4873](../src/uring.rs#L4873)) | The JS boundary copy is the architectural ceiling, not a phase-2 optimization. |
| JS sends copy `Buffer` into native-owned bytes before submission. | `send` ([lib.rs:451](../src/lib.rs#L451)), `queue_tcp_send` ([uring.rs:5072](../src/uring.rs#L5072)) | Send-side zero-copy claims must distinguish kernel page-pinning from JS/native copies. |
| JS commands already use bounded mpsc + eventfd wake. | `enqueue_command` ([lib.rs:304](../src/lib.rs#L304)), `drain_tcp_commands` ([uring.rs:4040](../src/uring.rs#L4040)) | The command source is a reusable work ingress — and, as it turns out, central to zero-copy recycle. |
| `TransportStats` is already `Arc`'d and folded into `ServerInfo`. | [`src/uring.rs:814`](../src/uring.rs#L814) | Composable stats are a foundation to generalize, not rebuild. |
| `ReadMulti` exists in the vendored `io-uring` 0.7.12. | `opcode::ReadMulti` in crate source | File read streams have a multishot primitive — attempt it before linked chains. |
| `AsyncCancel`, `MsgRingSendFd`, `EpollCtl`, `Futex*`, `Timeout`, `WaitId`, `PollAdd` all exist. | io-uring 0.7.12 | The whole opcode space is in reach; net and fs are the first two tenants, not the boundary. |
| napi finalizers run on the **JS thread** (napi8). | napi 3.9.4, `napi_create_external_arraybuffer` | Load-bearing: under single-issuer, the finalizer *cannot* recycle a ring slot directly. |

## The convergent architecture, stated tightly

The current code fuses five independent axes into one worker body. The
destination keeps them independent.

1. **Runtime** — process-scoped owner of resource *ledgers*: BGID allocation
   (retires hardcoded [`BGID = 7`](../src/uring.rs#L30)); `RLIMIT_MEMLOCK`
   accounting across pbuf/fixed/ZCRX pools so over-subscription is a startup
   error not a runtime surprise; op-tag range allocation so domains claim
   non-colliding slices of the op byte; fixed-file table policy; stats
   aggregated by runtime/executor/ring/domain/op; cached capability probes
   that report *active* behavior, not just kernel support; graceful shutdown
   ordering. **Domain-blind, ring-count-aware.**
2. **Executor** — drives ≥1 rings on ≥1 threads. The concept the current code
   is missing: it decouples **isolation** (rings + budgets + registries) from
   **parallelism** (threads). Placement follows a wait-discipline rule derived
   from flavor (see §Executor).
3. **Ring** — kernel `io_uring` + registered resources, with **flavor** as a
   first-class axis. Five flavors (see §Ring).
4. **Domain** — a pluggable `Domain` (op-tag range + sources + cancellable
   registry + SQE builders + dispatch + maintain + shutdown + fallback). net
   and fs are the first two *reference* implementations; the boundary is a
   public extension point.
5. **JS handle** — how JavaScript *observes* a native request id; not the
   domain. Promise (one-shot terminal) / Readable·Writable·async-iterator
   (finite ordered) / EventEmitter·subscription (infinite until cancel) /
   diagnostics.

The honest seam — the load-bearing invariant that replaces the earlier "core
is ring-count-blind" over-reach:

> **The runtime is domain-blind; domains are topology-blind.** The runtime
> obviously knows how many rings exist — that is its job (BGID, memlock, fixed
> files, stats, executor placement exist *because* rings are plural). What is
> genuinely testable is that the runtime compiles and links with **zero
> domains present**, against a synthetic no-op domain in tests, and that a
> domain author never names a ring, a thread, a flavor, or an executor. That
> is what makes the domain boundary a real public extension point rather than
> a name for "the two transports we shipped."

## The five axes, in detail

### 1. Runtime

Replaces implicit globals and hardcoded constants with explicit ledgers.
Responsibilities:

- Allocate buffer group ids instead of [`BGID = 7`](../src/uring.rs#L30).
- Account `RLIMIT_MEMLOCK` across pbuf rings, registered buffers, ZCRX regions,
  and future fs fixed-buffer pools.
- Allocate op-tag ranges so domains do not collide in the top byte of
  `user_data`.
- Own fixed-file table policy: disabled, table-per-ring, or handoff-installed.
- Aggregate stats by runtime, executor, ring, domain, and JS surface.
- Cache and expose capability probes — "kernel supports opcode" ≠ "this ring
  currently uses this path."
- Own graceful shutdown ordering: stop sources → cancel/drain in-flight →
  settle JS handles → release slots → unregister buffers/files → close fds once.

### 2. Executor — placement by wait-discipline class

An executor owns one thread (or a small pinned set) and drives a set of rings
whose flavors are *compatible with that thread being their sole issuer*.
**Its poll strategy is derived from its rings' flavors.** This coupling is not
optional — it falls out of kernel semantics:

- **`defer_taskrun` requires `single_issuer`** (kernel-enforced). A
  single-issuer ring is submitted-to and reaped-by exactly **one** thread,
  ever. So one thread may own *many* single-issuer rings, but a ring may
  **never** be driven by two threads or migrate between them. "N rings on M
  threads" is only legal as *many-rings-per-thread*, never one-ring-per-many.
- **SQPOLL brings its own kernel thread** — the poller. Its userspace side
  barely runs (write SQEs, reap CQEs, optional `IORING_ENTER_SQ_WAKEUP`). Near-
  zero userspace cost is why it suits an *idle* latency tier, but it spends a
  kernel thread, so it does not scale to many tiers.
- **`attach_wq`** lets rings in one executor share the kernel async-worker
  pool, bounding kernel-side thread proliferation when one executor owns
  several rings.

Therefore the runtime must **place rings into executors by compatible wait
discipline**, not arbitrarily. The clean rule: *an executor owns rings of one
wait-discipline class* (taskrun-enter, sqpoll-wake, blocking-timeout); mixing
requires a deliberate dominant-strategy choice, reported. This makes the lean
topology real **and** correct: admin/high/normal/bulk as **four `taskrun` rings
on one executor thread** (each its own budget, BGID, registry — full *resource*
isolation) instead of four idle threads each on a 100 ms timeout.

The honest cost, which must not be waved away: sharing a thread trades
**failure** isolation (a panic takes every ring on the thread), even as it
preserves *resource* isolation. So executor placement is an explicit per-tier
knob:

| Isolation mode | Meaning | Use |
|---|---|---|
| `thread` | One executor thread owns one ring or one critical ring set. | Admin/control plane, ZCRX, tiers that need failure isolation. |
| `shared` | One executor owns several compatible rings. | Mostly idle tiers, bulk groups, where resource isolation is enough. |

The executor is precisely where a deployment trades thread count against
failure-blast-radius. That trade is the entire point of the abstraction and
must be visible, not implicit.

### 3. Ring — five flavors

Flavor is the single biggest per-ring performance decision and belongs in the
type system, not a helper function. All five are reachable in io-uring 0.7.12.

| Flavor | Setup | Default role |
|---|---|---|
| `taskrun` **(default candidate)** | `single_issuer` + `defer_taskrun`, optionally `coop_taskrun` / `taskrun_flag` / `no_sqarray` where supported | Almost everything; ZCRX already ships 2 of 3 ingredients ([uring.rs:2153](../src/uring.rs#L2153)). |
| `sqpoll` | `taskrun` + `setup_sqpoll(idle)` [+ `setup_sqpoll_cpu`] | Latency/admin tiers that can spend a kernel poll thread. |
| `zcrx` | `taskrun` + CQE32 + NIC queue registration | Hardware-bound receive; the vanguard, not an exception. |
| `iopoll` | `setup_iopoll` | Direct-I/O file rings (high-throughput fs); kernel-gated, niche. |
| `compat` | `IoUring::new` (plain) | Fallback when modern flags fail or are disabled. |

The driver becomes a **small family keyed by flavor**, not one blocking loop
straining to absorb a divergent ZCRX path. "ZCRX is special" dissolves — it is
one flavor among five, the most aggressive one. Plain rings follow ZCRX's
lead rather than the reverse. `compat` is reached only through the same
`RingFlavor` interface and is reported. Every ring reports `flavorRequested`,
`flavorActive`, setup flags, probe results, and downgrade reason.

### 4. Domain — pluggable behavior

The `Domain` trait, in pseudo-Rust, with cancellation and fallback hooks:

```rust
trait Domain {
    const NAME: &'static str;
    fn tag_range(&self) -> OpRange;                   // its slice of the op byte
    fn arm_sources(&mut self, ring: &mut RingCtx) -> Result<()>;
    fn drain_commands(&mut self, ring: &mut RingCtx) -> Result<()>;
    fn dispatch(&mut self, ring: &mut RingCtx, cqe: Completion) -> Result<()>;
    fn cancel(&mut self, ring: &mut RingCtx, request_id: u64) -> Result<()>;   // day-one
    fn maintain(&mut self, ring: &mut RingCtx) -> Result<()>;                   // idle sweeps, drain
    fn shutdown(&mut self, ring: &mut RingCtx, mode: ShutdownMode) -> Result<()>;
    fn fallback(&mut self, op: u8) -> FallbackKind;                            // no-opcode arm
}
```

A domain never sees a ring, thread, flavor, or executor — it receives
`RingCtx` services from the runtime. net and fs are the first two reference
implementations. The **opcode space is the mandate, not scope creep**:

| Future domain | io_uring primitives | Direction |
|---|---|---|
| `timer` | `Timeout`, `TimeoutRemove`, `TimeoutUpdate` | High-resolution timer wheel; deadlines for every other domain. |
| `poll` | `PollAdd`, `PollRemove`, `EpollCtl`, `EpollWait`, inotify-fd polling | Legacy fd bridge; app-owned fd readiness; watchers. |
| `sync` | `FutexWait`, `FutexWake`, `FutexWaitV` | Runtime internals first; `SharedArrayBuffer`-backed JS sync later. |
| `process` | `WaitId`, pidfds | Child-process reaping without the SIGCHLD race. |
| `device` | `UringCmd16`, `UringCmd80` | Opt-in advanced device plugins. |
| `copy` | `Splice`, pipes, fixed files | Zero-copy file/socket transfer. |

If adding `timer` later requires violating the runtime/domain seam, the seam
was wrong. That is the test.

### 5. JS handle — four shapes over one Bus

The JS handle is not the native domain. It is the way JavaScript observes a
native request id. The runtime emits completions; JS handles interpret them.

| Native completion stream | JS handle | Examples |
|---|---|---|
| One completion, terminal | `Promise<T>` | `stat`, `open`, `unlink`, `close`, `fsync` |
| Ordered finite completions, terminal | `Readable` / `Writable` / async iterator | `createReadStream`, `createWriteStream`, finite reads |
| Ordered unbounded until cancel/close | `EventEmitter` / `Readable` / subscription | TCP recv, inotify watch, poll bridge |
| Control stream | diagnostics handle | stats, health, capability changes |

This split prevents the runtime from caring whether JS wants a Promise or a
stream. One mechanism, four handle shapes.

## The central substrate

Streaming, zero-copy, command sources, and backpressure are **one subsystem,
not four concerns**. This is the spine of the architecture; everything
downstream rides it. The substrate unifies two formerly-separate north stars
(zero-copy-to-`Buffer` and stream-native emission) into a single mechanism.

### Two jobs, two mechanisms (resolving the streaming muddle)

The v1 docs each picked a different wrong-or-partial stream primitive by
conflating two genuinely different jobs. Separating them dissolves the muddle:

- **Byte ingestion** — recv, file read: bytes flow *in* until EOF/close →
  **a multishot op into the provided-buffer ring**. `RecvMulti` for net
  (already in use, [uring.rs:1461](../src/uring.rs#L1461)) and **`ReadMulti`**
  for fs. One SQE yields an ordered stream of completions, each handing back a
  buffer id; no userspace reorder buffer; **flow control is buffer
  availability** — stop re-providing slots when the JS consumer is behind,
  resume when leases return. This is the demand-driven stream.
  `IOSQE_IO_LINK` is the wrong tool: you cannot know a stream's length up
  front, and chain fail-the-rest is not stream semantics.

- **Ordered op sequences** — do A then B then C with kernel-enforced order:
  write-then-`fsync`, write at an offset computed by a preceding op, a bounded
  read-ahead window → **windowed `IO_LINK`**. Bounded chains whose in-order +
  fail-the-rest semantics *match* the operation; the window size is the
  backpressure unit. This is `copyFile` via `Splice`, durable write paths, and
  bounded read-ahead — not byte streams.

So `createReadStream` is multishot `ReadMulti` ingestion; a durable
`write({flush:true})` is a windowed write→fsync link. Two jobs, two tools.

### BufferLease + generation guard

The zero-copy contract: a `BufferLease` is a JS-visible handle to bytes owned
by a ring resource.

```text
BufferLease {
  runtime_id, ring_id, pool_id, slot_id,
  generation,        // guards stale finalizers and double-release
  len, mode,         // mode: zero_copy | copy (copy is a chosen fallback, counted)
  buffer,            // external JS Buffer backed directly by the slot
  release()
}
```

`buffer` is an external JS `Buffer` backed *directly* by a pbuf slot / fixed-
buffer slot / ZCRX area when the runtime can make that safe
(`napi_create_external_arraybuffer` + finalizer, verified available under
napi8). No copy from NIC/disk to JS. The `generation` field is what makes this
safe: each slot carries a generation; a lease holds the generation it was
issued at; the worker bumps the generation when a slot is force-reclaimed
(shutdown, cancel, stream destroy). A stale finalizer that fires *after*
reclaim writes an old generation, which the executor drops as a no-op. This
is the guard against double-release and use-after-reclaim, made mechanical.

### The recycle ring (a derived consequence, not a bet)

Under the `taskrun` flavor, only the ring's owning executor thread may submit
the re-provide SQE. But napi finalizers run on the **JS thread**. So
`release()` and the finalizer *cannot* recycle the slot directly — they must
hand recycle work back to the owning executor.

**The decision: a dedicated per-ring lock-free MPSC recycle ring.** This is
not a bold bet to attempt against a command-channel alternative. It is a
*derived consequence* of the BufferLease + generation + single-issuer design.
Three reasons the command channel is the wrong shape:

1. **Recycle is a different traffic class.** Recycle writes are high-rate,
   fixed-size, allocation-free slot-id writes — nothing like a send/close
   command. Welding them onto the command channel inherits wakeup and batching
   costs designed for a different traffic profile.
2. **It is the natural home for the generation guard.** The recycle ring is
   where stale-finalizer and double-release detection happens; making it a
   dedicated structure makes the BufferLease safety story mechanical.
3. **The try-big posture exists to front-load audacious destination-shaping
   bets** (modern flavor, zero-copy `Buffer`, `MsgRingSendFd`). The recycle
   back-channel is hot-path plumbing where the "safe" default (command
   channel) is genuinely the wrong shape, not merely unproven. Treating it as
   a bet inverts the cost of unwinding.

`release()` and the finalizer both write `(pool_id, slot_id, generation)` to
the recycle ring; the owning executor drains it each tick, validates the
generation, and re-provides the slot. Cooperative `release()` is the fast path;
the finalizer is the safety net; the generation makes both idempotent. The one
open question is whether draining each tick adds a tick of recycle latency
under load, at which point the recycle fuses into the CQ drain inline — but
the dedicated ring is the starting point.

### Copy-on-pressure (the liveness valve)

Pure zero-copy will starve: JS holds Buffers → slots can't recycle → the
multishot op stalls for lack of buffers (already a counter,
`recv_buffer_starvation`, [uring.rs:6052](../src/uring.rs#L6052)); GC finality
is non-deterministic and arrives *after* the pressure. The honest design is
**copy-on-pressure as the default**, in an explicit per-ring pressure state:

| State | Behavior |
|---|---|
| healthy | Deliver zero-copy leases. |
| low free slots | Prefer cooperative backpressure: pause stream pull, stop re-arming where possible. |
| critical free slots | Copy current completion into heap, recycle slot immediately, count `copyOnPressure`. |
| exhausted | Apply edge policy: pause, shed, fail, or close depending on domain/tier. |

This is the current copy behavior ([alloc.md](./alloc.md) Gap 3's cost) used
as a *pressure valve* rather than the baseline. Counters must disaggregate
`leasedZeroCopyBytes` / `copiedBecausePressure` / `copiedBecauseCompat`.
Copy-on-pressure is **mandatory** — it is the price of attempting zero-copy at
all; without it, the zero-copy path deadlocks ingestion for want of buffers.

### Command source (expanded ingress)

The command source is no longer just JS send/close. It is the ring-owner
ingress for:

- JS sends and closes.
- Cancellation (`AbortSignal`, `destroy()`, timeout).
- Handoff fallback when `MsgRingSendFd` is unavailable.
- Runtime diagnostics commands.

(Buffer lease recycle uses the dedicated recycle ring above, not the command
source.) This makes command capacity, batching, and wake strategy part of the
runtime hot-path design.

### Backpressure — one vocabulary at every bounded edge

Every bounded edge gets an explicit policy ∈ {`pause`, `shed`, `copy`,
`fail`}:

| Edge | Examples | Policies |
|---|---|---|
| Ring slots | pbuf, fixed read buffers, ZCRX packets | pause, copy-on-pressure, shed/fail |
| SQ/CQ depth | too many in-flight ops | pause source, batch, reject |
| Command source | sends, cancels, diagnostics | pause producer; count drop only for explicitly droppable diagnostics |
| Recycle ring | slot returns | pause ingestion (backpressure is symmetric) |
| Handoff channel | listener → pool | pause accept, shed fd with close, degrade tier — **a full handoff queue is a leaked fd, never a silent drop** |
| JS completion queue | TSFN / bus | batch, pause native source, shed diagnostics |
| Stream demand | `highWaterMark`, async-iterator pull | pause read/recv, resume on demand |

Silent drops are bugs except for explicitly droppable diagnostics.

### The substrate, assembled

```mermaid
flowchart LR
    subgraph sources["ingestion (op sources)"]
        MS["multishot op<br/>RecvMulti / ReadMulti<br/>(byte ingestion)"]
        OS["windowed IO_LINK<br/>(ordered op sequences)"]
        SH["one-shot op"]
    end

    subgraph bus["Completion Bus"]
        C["Completion&#123;runtime_id, ring_id, domain_id,<br/>request_id, sequence, op, result, flags, payload&#125;"]
    end

    subgraph handles["JS handle map&#123;request_id&#125;"]
        P["Promise<br/>(one-shot, settle on terminal)"]
        RS["Readable / Writable<br/>(finite stream)"]
        EE["EventEmitter / subscribe<br/>(infinite stream)"]
    end

    MS --> C
    OS --> C
    SH --> C
    C -->|"TSFN batch"| P
    C -->|"TSFN batch"| RS
    C -->|"TSFN batch"| EE

    BL["BufferLease&#123;slot, generation, buffer&#125;"]
    C -.->|"zero-copy payload"| BL

    RR["per-ring recycle ring<br/>(lock-free MPSC, drained by executor)"]
    BL -->|"release() / finalizer<br/>(JS thread)"| RR
    RR -->|"generation guard"| RP["re-provide slot<br/>to pbuf-ring"]

    CAN["cancel(request_id)<br/>AsyncCancel + generation bump"]
    CAN -.->|"bump generation"| RR
    CAN -.->|"settle aborted"| handles
```

## Cancellation, woven through the lifecycle

A Node-faithful runtime must cancel: `AbortSignal` in `fs/promises`,
`stream.destroy()`, connection close, timeout. The crate has `AsyncCancel`;
ferrings uses it nowhere today. Retrofitting cancellation into a registry
that assumed one-shot completion is exactly the kind of unwind the try-big
posture exists to avoid, so it is designed across all layers from day one —
and it composes with the BufferLease generation guard:

- A `request_id` **is** the cancellation handle. `cancel(request_id)` submits
  `AsyncCancel` against the in-flight SQE found via the domain registry,
  **bumps the generation** of any leases the request holds (so late
  completions/finalizers no-op), and settles the JS handle as aborted.
- The **cancel/complete race** is handled by the registry tracking
  "cancel-requested"; whichever of the cancel-CQE or the op-CQE lands first
  wins, the other is dropped by generation/state check. This is the "registry
  entry dropped exactly once" invariant made operational — completion, cancel,
  shutdown, and JS-handle-abandonment converge on one cleanup path.
- **Timeouts** are a `Timeout` op linked to the request (`IO_LINK`), giving
  deadline semantics for any domain for free — the timer domain serving the
  others, as the future-domains table anticipates.

Cancellation, BufferLease generations, and exactly-once registry cleanup are
**one lifecycle**, not three features.

## Completion Bus + JS handles

Every submitted SQE carries an op tag (from the domain's range) and a token —
usually a request id, connection id, or slot id. Every CQE becomes a structured
`Completion`, batched to JS:

```text
Completion {
  runtime_id, ring_id, domain_id,    // routing
  request_id, sequence,              // correlation + ordering
  op, result, flags,
  payload                            // slot id for BufferLease; inline statx; etc.
}
```

The JS side keeps `Map<request_id, handle>`. A one-shot Promise deletes the
handle on the first terminal completion. A finite stream keeps it until EOF or
cancel. An infinite stream keeps it until close. **One mechanism, four handle
shapes** (table above). This replaces the ad-hoc `TcpEvent` + `event_type`
string per event ([alloc.md](./alloc.md) Gap 2).

## Transparent acceleration with uniform fallback

[`fs.md`](./fs.md) documents that chmod/chown/utimes/readdir/realpath have no
io_uring opcode, and net has no TLS. A drop-in that silently can't do half of
`node:fs` is not a drop-in. The honest and *more powerful* framing: **ferrings
is a transparent acceleration layer.**

- The public surface is API-identical to `node:fs`/`node:net`.
- Each op is io_uring-accelerated where an opcode wins and **transparently
  falls back** to the syscall/libuv path where it does not.
- The capability surface reports which is which; the **accel-vs-fallback ratio
  is a required per-op counter** (see Observability).
- The fallback list becomes a designed seam (`domain/fs/fallback.rs`, a
  domain's `fallback(op)` arm), not an embarrassment.

Fallback is part of the architecture, but it is not the architecture. Every
aggressive path has a fallback behind the same interface, with required
reporting. **Silent fallback is a bug; fatal fallback can be a user-selected
policy.** Fallback is invisible to the caller, visible to the operator.

## Topology dissolution

The earlier docs put `topology/` as a layer above `runtime/`. That is
dishonest: a timer domain doesn't hand off fds; an fs domain doesn't route by
tier. The correct split:

- **Handoff and routing are net-domain behavior** — they live in
  `domain/net/{handoff,routing,backpressure}`.
- **Resource accounting and ring placement are runtime concerns** — they live
  in `runtime/{ledger,executor,placement}`, because all domains use them.

The runtime offers only the handoff *primitive* (`MsgRingSendFd` + fixed-file
install) as a service. The priority-tier product is a *net-domain deployment
shape* on the runtime, not a separate architectural concern.

Net handoff specifics:

- **Handoff** — attempt `MsgRingSendFd` first (kernel-mediated, no userspace
  queue, no eventfd); fall back to mpsc+eventfd only behind the same `Handoff`
  trait with counters. Do not build mpsc-first and entrench it.
- **Routing** — listener-bound (separate sockets per tier, near-free) as the
  starting point; source-addr rules; peek-then-handoff (needs `AsyncCancel`)
  deferred until a workload demands it.
- **Fixed-file tables** (`IORING_REGISTER_FILES` + `fixed_fd`) — the thing
  that makes handoff cheap by cutting per-op `fget`. Architecturally
  first-class, optional acceleration.
- **fd ownership** — one closing owner, one atomic transfer boundary, no
  listener close after handoff, no target use before receipt. Non-negotiable.

## Observability as a runtime API

A substrate others build domains on must be introspectable. `ServerInfo` is
not enough. The runtime exposes structured diagnostics:

- Per runtime, executor, ring, domain, op, and JS-handle counters.
- Ring flavor requested vs active, setup flags, downgrade reasons.
- Memlock budget, BGID allocation, fixed-file table usage.
- Buffer slot pressure, lease lifetimes, recycle latency, finalizer recycle
  count, copy-on-pressure-by-reason (`copiedBecausePressure` /
  `copiedBecauseCompat` / `leasedZeroCopyBytes`).
- Command source depth, recycle ring depth, TSFN/completion queue depth.
- Cancellation requested, cancellation won, completion won race, cancel
  failures.
- Handoff attempted, handoff mode, handoff latency, rejected/shed handoffs.
- **Accelerated vs fallback per operation** (so an operator sees ferrings
  silently running readdir on a syscall).

`TransportStats` is already `Arc`'d and folded into `ServerInfo`
([uring.rs:814](../src/uring.rs#L814)); generalize it. Observability is how
transparent-fallback and copy-on-pressure become *operator-visible*, which is
the only way they stay honest.

## Node surface strategy

Three layers, no silent mutation of builtins:

| Surface | Purpose | Posture |
|---|---|---|
| `ferrings/runtime` | runtime construction, diagnostics, topology, capability reports | ferrings-specific API |
| `ferrings/net`, `ferrings/fs/promises`, `ferrings/fs` | Node-shaped modules over the runtime | track Node behavior; proven by conformance harness against builtins |
| optional register/loader hook | controlled shadowing of `node:net`/`node:fs` | opt-in and loud; **never** silent monkey-patching |

The JS facades hold the `Map<request_id, handle>` and the `release()`/
finalizer signals — the JS half of the streaming substrate and the
cancellation registry. They are transparent-acceleration backends, not
adapters.

`worker_threads` are a surface and lifecycle question: the runtime is driven
by native Rust threads first, but the handle model should be proxyable to a
worker thread, transferable as a control handle, and observable from multiple
JS isolates without violating single-issuer rules. An executor *may* be a
`worker_thread`; whether registered buffers and fixed-file tables can be
shared across the worker boundary is a real kernel/napi question, attempted as
the Node-integration proof.

## Source shape

Adopt gpt's planes (domains plug sideways into the runtime; only JS surfaces
sit above it), with the recycle ring and cancellation made explicit, and
`iopoll` in the flavor module:

```text
src/
  lib.rs

  napi/            FFI boundary
    mod.rs
    runtime.rs     RuntimeHandle, topology config, diagnostics
    net.rs         Node-shaped net surface + compatibility events
    fs.rs          fs/promises, fs streams, FileHandle
    handles.rs     Promise / stream / subscription handle glue
    buffer.rs      BufferLease, release/finalizer bridge
    options.rs
    info.rs
    caps.rs

  runtime/         domain-blind, ring-count-aware
    mod.rs
    ring.rs        RingId, RingCtx, queue geometry
    flavor.rs      compat / taskrun / sqpoll / zcrx / iopoll builders
    executor.rs    placement by wait-discipline class; isolation knob
    driver.rs      flavor-keyed driver family (replaces six run_*_inner)
    op.rs          op-tag allocator, user_data packing, request ids
    registry.rs    common cancellable registry contracts
    completion.rs  Completion Bus + delivery batching
    command.rs     JS→worker command source (sends, cancels, control)
    recycle.rs     per-ring lock-free slot-return ring + generation guard
    cancel.rs      AsyncCancel by request_id; cancel/complete race
    ledger.rs      BGID, memlock, fixed buffers, fixed files
    stats.rs       per-ring/domain/op incl. accel-vs-fallback ratio
    observe.rs     metrics + diagnostics snapshots
    caps.rs        capability matrix; "supported" ≠ "used"
    buffers/       provided.rs, fixed.rs, zcrx.rs, lease.rs

  domain/          topology-blind extension point
    mod.rs         the Domain trait
    net/           listener.rs, pool.rs, connection.rs, handoff.rs,
                   routing.rs, backpressure.rs
    fs/            request.rs, builders.rs, stream.rs, stat.rs, fallback.rs
    timer/  poll/  sync/  process/  device/  copy/   (future, trait-constrained)

  zcrx/            a flavor module, not an exception
    abi.rs
    probe.rs
```

Dependency rule, strict and enforced by visibility:
`napi → domain (+ runtime); domain → runtime (siblings over runtime, never
each other); runtime → kernel`. The load-bearing test: `runtime` and the
`Domain` trait compile and link with **zero domains present**, against a
synthetic no-op domain in CI.

## Invariants

Ten. The first eight are structural; the last two are demanded by the bold
bets.

1. **A ring owns its registered resources.** pbuf slots, fixed buffers, ZCRX
   packets, fixed-file slots do not cross rings without an explicit runtime
   transfer protocol.
2. **An fd has exactly one closing owner.** Handoff has one atomic ownership
   boundary; the source never closes after transfer, the target never uses
   before receipt.
3. **A registry entry is dropped exactly once.** Completion, cancel, shutdown,
   and JS-handle-abandonment converge on one cleanup path (made operational by
   generations + the cancel/complete race resolution).
4. **A leased slot is live-in-JS XOR available-to-kernel, never both** —
   enforced by the generation guard on the recycle ring.
5. **The fast path does not branch on inactive domains.** A runtime with only
   net loaded does not execute fs/timer/plugin checks per packet; the flavor
   default must not regress the README benchmark.
6. **Backpressure is explicit at every bounded edge**, each with a named
   `pause`/`shed`/`copy`/`fail` policy.
7. **Capability reports describe *active* behavior**, not just kernel support;
   every fallback is counted and visible to the operator, invisible to the
   caller.
8. **The runtime compiles and links without any built-in domain** — tested
   against a synthetic no-op domain. Runtime types are free of socket/path/
   Promise/facade types.
9. **No silent slot starvation** (bold bet). The copy-on-pressure valve and
   slot-pressure backpressure are mandatory, not optional — the price of
   attempting zero-copy at all.
10. **Failure isolation is an explicit executor knob**, not a free property of
    thread-per-ring. Sharing a thread trades failure isolation; the deployment
    chooses per tier via `isolation: "thread"` / `"shared"`.

## Roadmap — vertical cuts, spine front-loaded

The sequencing rule:

> **Structural, reversible work may stage. Feature work leads with the
> aggressive form and treats the fallback as a contingency, not a default. A
> stage is wrong if it entrenches a design that must later be unwound.**

Vertical cuts over horizontal phases: each cut proves the *whole stack* on one
path, so no safe intermediate API becomes load-bearing. Front-load the spine.

- **Cut 0 — alloc discipline + BGID allocator, in place.** Land
  [`alloc.md`](./alloc.md) Gap 1/2 (completion-drain `Vec` reuse,
  `event_type`-as-discriminator) and retire `BGID = 7` in today's `uring.rs`.
  Both are preconditions for any second ring or higher request rate; neither
  entrenches anything. Smallest diff; protects the benchmark before reorg.
- **Cut 1 — carve the runtime spine by code motion.** Pull ring, op-tag
  packing, buffers, command channel, stats, error, ZCRX, caps out of
  `uring.rs` as `pub(crate)` re-exports. Attempt `taskrun` as the default
  candidate ring flavor, fall back to `compat` through capability reporting.
  **Measure `taskrun` vs `compat` on the README benchmark here — this is the
  kill-criterion gate for the default.** No behavior change otherwise.
- **Cut 2 — current TCP as a `Domain`, public API unchanged.** Port net onto
  `Domain` + Completion Bus; `createTcpServer` and the README benchmark must
  not move. The compat facade may still emit `eventType` strings; the native
  bus must not. Proves the trait on a real domain.
- **Cut 3 — BufferLease spike on recv.** pbuf-slot external Buffers,
  `release()` + finalizer + the dedicated recycle ring + generation guard +
  slot-pressure policy + copy-on-pressure default. Retrofit net recv onto it
  (proves it on a known workload). **Hardest, highest-leverage cut; everything
  streaming rides it.**
- **Cut 4 — cancellation.** `AsyncCancel` by `request_id`; the cancel/complete
  race; generation-bump on cancel; aborted terminal states across handle
  shapes. Woven into the registry Cut 2 built.
- **Cut 5 — `MsgRingSendFd` handoff spike.** With fixed-file tables, behind a
  `Handoff` trait; mpsc+eventfd is the contingency *behind the same trait*,
  counted.
- **Cut 6 — fs stream before fs breadth.** Prove `stat`/`open`/
  **`createReadStream` (`ReadMulti` + BufferLease)**/`write`/`close` through
  the request slab and the bus. If the architecture cannot host
  `createReadStream` cleanly, it is the wrong architecture for Node — so prove
  it early, not last. No-opcode ops use `fallback(op)`.
- **Cut 7 — Node-shaped surfaces + conformance harness.** `ferrings/fs/promises`,
  `ferrings/fs`, `ferrings/net` over the same domains; conformance tests
  against Node builtins; opt-in loud loader, no monkey-patching.
- **Cut 8 — executor multiplexing + future domains.** Drive several idle
  tiered rings from one executor (proving isolation ≠ idle-thread-count); keep
  dedicated executors as the `isolation: "thread"` choice. Then
  `timer`/`poll`/`sync`/`process`/`device` as new domains proving the extension
  point.

Every cut leads with its aggressive form and pre-commits the kill-criterion;
the fallback lives behind the same interface and reports itself.

### Bold bets and kill-criteria

| Bet (aggressive form) | Fallback | Kill-criterion (signal to retire) |
|---|---|---|
| `taskrun` flavor as default ring | `compat` blocking | Kernel rejects it on a target kernel, **or** it regresses the README benchmark vs `compat` (measured first — the one bet that could undermine the shipping product). |
| `sqpoll` for admin/latency tier | eventfd-woken `taskrun` | SQPOLL's kernel-thread cost outweighs the wakeup-latency win at the tier's actual load. |
| `BufferLease` external buffers + copy-on-pressure default | recycled-`Vec` freelist ([alloc.md](./alloc.md) Gap 3.2) | Copy-on-pressure valve fires on a large fraction of completions at target load (zero-copy path rarely actually taken). |
| Dedicated recycle ring (derived) | fuse recycle into CQ drain inline | Adds a tick of recycle latency under load. |
| `MsgRingSendFd` handoff (direct) | `TcpCommand::Handoff` over mpsc+eventfd | Not measurably cheaper than mpsc on target kernels, or fd-table setup proves unworkable. |
| N tiers as N rings on one executor (`isolation: "shared"`) | thread-per-ring (`isolation: "thread"`) | Shared-executor failure-coupling unacceptable for the tier. |
| `ReadMulti` streaming fs reads | sequential demand-driven reads | Multishot read mis-orders or over-reads past `highWaterMark` uncontrollably. |
| Transparent `node:fs`/`node:net` acceleration | explicit `ferrings/*` modules only | Conformance harness shows unacceptable behavioral divergence from Node builtins. |

## Open questions that survive the synthesis

These are measurement-gated, not architectural — the spine is settled. They
are resolved by building and measuring, not by more synthesis.

- **Does `taskrun` default match-or-beat the blocking driver on *this*
  workload?** ferrings' published numbers come from the blocking loop; single-
  issuer+defer is best-practice in general but must be proven on the existing
  fast path. The Cut-1 kill-criterion gate.
- **Does the dedicated recycle ring add a tick of latency under load?** If so,
  fuse recycle into the CQ drain inline. The mechanism question of the
  BufferLease design.
- **Mixed-flavor executors: group internally by wait-discipline class, or
  forbid mixing?** Placement rule says one class per executor; whether one
  executor may hold multiple classes (with a dominant strategy) is unresolved.
- **Does `worker_thread`-backed execution respect single-issuer cleanly?**
  Whether registered buffers and fixed-file tables can be shared across the
  worker boundary without violating single-issuer is a real kernel/napi
  question, attempted as the Node-integration proof, not assumed.
- **Does priority need CPU scheduling atop ring isolation?** Attempt
  ring+budget+executor isolation alone first; layer `nice`/`SCHED_BATCH`/
  cgroups only on measured insufficiency.
- **Does `ReadMulti` mis-order or over-read past `highWaterMark`
  uncontrollably on real filesystems?** The Cut-6 kill-criterion.

## Relationship to the corpus

This doc is the **convergent position** across six predecessor docs. It
supersedes none of them as a record — each holds a unique contribution — but
it is the synthesis to build from.

- [`architecture.md`](./architecture.md) — the original apex; the tidy-refactor
  baseline the bold docs reached past. Bones kept: Ring/Worker/Domain split,
  op-tag/token/registry triad, phased sequencing for structural work, the
  three original invariants (failure isolation, fast path, honest caps).
- [`arch-review.glm.md`](./arch-review.glm.md) — the v1 critique that
  motivated the bold docs; source of the north-star framing and try-big
  posture.
- [`arch.glm.md`](./arch.glm.md) — the "io_uring runtime for Node" thesis;
  the `core`→`runtime` rename; the pluggable-domain/opcode-space mandate; the
  testable domain-blindness invariant (compiles+links against a no-op domain).
- [`arch.opus.md`](./arch.opus.md) — the streaming-substrate unification;
  `ReadMulti` over linked chains; the finalizer-thread insight; copy-on-
  pressure; flavor/executor coupling; the `isolation` knob; cancellation
  first-class; transparent-acceleration reframing; observability-as-product;
  kill-criteria operationalized.
- [`arch.gpt.md`](./arch.gpt.md) — the five-axes framing; `iopoll`; the
  Completion Bus contract; `BufferLease` with generation ids; the pressure-
  policy enum; topology dissolution (handoff/routing in `domain/net`); the
  three-layer Node surface with no monkey-patching; "fallback is part of
  architecture but not the architecture"; the 8-invariant set; the pseudo-Rust
  Domain trait shape; the vertical-cut attack plan.
- [`arch.glm2.md`](./arch.glm2.md), [`arch.gpt2.md`](./arch.gpt2.md),
  [`arch.opus2.md`](./arch.opus2.md) — the three v2 cross-syntheses whose
  convergence is the signal this doc builds on. opus2's Advance 1 (two jobs,
  two mechanisms), Advance 2 (dedicated recycle ring), and Advance 3 (executor
  placement by wait-discipline) are adopted as the spine; glm2's concrete
  artifacts (trait, invariants, tables, module tree) and gpt2's substrate
  framing and edge tables are adopted as structural sections.
- [`arch-review.glm2.md`](./arch-review.glm2.md) — the v2 comparison that
  prescribed this doc's composition.
- [`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md),
  [`alloc.md`](./alloc.md) — the reference substrate; fact-finding ground.
- [`structure.md`](./structure.md) — the source tree (needs revision against
  this layering: topology dissolves into `domain/net` + `runtime`; the flavor
  axis, executor, Completion Bus, BufferLease, recycle ring, and cancellation
  need module homes).

All advisory. The code, the kernel, and measurement decide.
