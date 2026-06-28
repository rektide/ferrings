# arch.glm2: the cross-synthesized io_uring runtime for Node

This is the synthesis across the three competing apex designs —
[`arch.glm.md`](./arch.glm.md), [`arch.opus.md`](./arch.opus.md), and
[`arch.gpt.md`](./arch.gpt.md) — and their shared ancestor
[`architecture.md`](./architecture.md). It is advisory, like every markdown
file in `.design/`. The code, the kernel, and measurement are authoritative;
this doc earns its place by being **more concrete than any predecessor and
honest about where it picks a side** in the genuine tensions between them.

The three apexes agree on more than they disagree: rename `core`→`runtime`;
flavor axis; executor decoupling; pluggable `Domain`; unified completion
mechanism beneath several JS handle shapes; zero-copy north star;
try-big-things-first; the whole opcode space as mandate. The synthesis below
is the intersection plus the resolution of the disagreements, with the
strongest concrete artifact from each predecessor adopted where it wins.

## What each predecessor contributed, and where this doc lands

| Question | glm | opus | gpt | glm2 resolution |
|---|---|---|---|---|
| Stream primitive | `IOSQE_IO_LINK` chains | `ReadMulti` (multishot read) | "chain windows" (hedged) | **`ReadMulti` primary**; linked chains demoted to a bounded-orchestration niche. opus corrects glm; gpt's hedge resolves toward opus. |
| Zero-copy posture | pure stage-3, slot-pressure backpressure | copy-on-pressure hybrid (GC finality unreliable) | `BufferLease` + pressure-policy enum (pause/shed/copy/fail) | **`BufferLease` contract (gpt) with copy-on-pressure as the default policy (opus), in an explicit pressure-policy enum (gpt).** Pure zero-copy is a strict-mode opt-in, not the default. |
| Finalizer thread | not addressed | **identified**: napi finalizers run on JS thread; single-issuer means only the owning thread submits; recycle must go via command channel → command channel is on the zero-copy hot path | not addressed | **opus, adopted and developed.** Recycle back-channel is architecture-gating open question #1. |
| Flavor × executor | treated as orthogonal | **coupled**: single-issuer ⇒ one thread owns many rings, ring never migrates; SQPOLL has its own kernel thread; `attach_wq` shares kernel workers | notes coupling, less developed | **opus, adopted.** Executor's poll strategy is derived from its rings' flavors; "N rings on M threads freely" (glm) is wrong. |
| Failure isolation | assumed free from ring separation | **explicit knob** (`isolation: "thread"` vs `"shared"`) | dedicated vs shared executor as policy | **explicit knob (opus+gpt).** Shared thread = resource-isolated but failure-coupled; the deployment chooses per tier. |
| Cancellation | absent | **first-class**: request_id is the cancel handle; `AsyncCancel`; day-one registry property | mentioned, not developed | **opus, adopted wholesale.** Retrofitting cancellation into a one-shot-assuming registry is the canonical unwind try-big exists to avoid. |
| "Drop-in" | drop-in for `node:*` | **transparent acceleration + uniform fallback** (chmod/readdir have no opcode) | three-layer surface, no monkey-patching, conformance harness | **all three.** Product target = Node-compatible surfaces proven by conformance harness (gpt); mechanism = transparent acceleration with designed fallback seam (opus); deployment = explicit `ferrings/*` modules, opt-in loader hook, never silent (gpt). |
| Flavors | 4 (modern/sqpoll/zcrx/blocking) | 4 (same) | **5** (+ `iopoll` for direct-I/O files) | **5 (gpt).** `iopoll` is real (`setup_iopoll`, lib.rs:334) and is the right flavor for direct-I/O fs tiers. |
| Completion mechanism | request-id correlation + linked chains | request-id correlation + demand | **Completion Bus** with structured `Completion { ring_id, domain_id, request_id, sequence, op, result, flags, payload }` | **gpt's Completion Bus**, with opus's demand-driven multishot ingestion as the stream primitive feeding it. |
| Buffer contract | implicit | implicit | **`BufferLease { ring_id, pool_id, slot_id, generation, len, buffer, release() }`** | **gpt, adopted.** `generation` guards stale-finalizer/double-release (gpt invariant). |
| Pressure policy | slot-pressure backpressure (unnamed) | copy-on-pressure valve | **enum: pause / shed / copy-on-pressure / fail** | **gpt's enum**, with copy-on-pressure as default (opus). |
| Topology placement | a layer | in runtime | **dissolved**: handoff/routing are net-domain behavior; resource accounting is runtime | **gpt.** Topology-as-a-layer is dishonest; a timer domain doesn't hand off fds. net owns its topology; runtime owns cross-domain resources. |
| Try-big operationalization | "fall back on demonstrated failure" | **kill-criteria table** (each bet has a pre-committed retirement signal) | fallback table with required reporting | **opus's kill-criteria + gpt's required-reporting column**, merged. |
| Invariant set | 3 (architecture.md's) | 3 + 2 bold-bet additions | **8 concrete invariants** (generation ids, one closing owner, registry dropped once, slot never both live+available, fast-path no branch on inactive domains, backpressure explicit everywhere, capability=active behavior, compiles without domains) | **gpt's 8 + opus's 2** (no silent slot starvation; fallback invisible-to-caller/visible-to-operator). |
| Domain trait shape | prose | prose + fallback arm | **pseudo-Rust** (NAME/tag_range/arm_sources/drain_commands/dispatch/maintain/shutdown) | **gpt's shape**, + opus's `fallback` arm, + cancellation hooks. |

The pattern: **opus sharpens mechanism and honesty (ReadMulti, finalizer-thread, copy-on-pressure, cancellation, kill-criteria); gpt sharpens structure and contract (Completion Bus, BufferLease, pressure enum, iopoll, topology dissolution, invariant set); glm supplies the reach and the posture.** glm2 takes the strongest concrete artifact from each and resolves the tensions as above.

## Thesis

> ferrings is a **domain-blind, ring-count-aware io_uring runtime for Node**.
> A process-scoped Runtime owns resource ledgers, ring flavors, executors, a
> request-id-correlated Completion Bus, a `BufferLease` contract with explicit
> pressure policy, cancellation as a day-one registry property, and a
> transparent-acceleration-with-fallback model. Domains (net, fs, and later
> timer/poll/sync/process/device) plug in via a `Domain` trait and never name
> a ring, thread, flavor, or executor. JS observes completions through four
> handle shapes over the one Bus. Node-compatible surfaces are the product
> target, proven by conformance, never by silent monkey-patching.

The load-bearing invariant pair, restated from opus because it is the honest
replacement for `architecture.md`'s over-reaching "core is ring-count-blind":

> **The runtime is domain-blind; domains are topology-blind.** The runtime
> obviously knows how many rings exist — that is its job. What is testable is
> that it compiles and runs with zero domains, and a domain author never
> names a ring, a thread, a flavor, or an executor.

## North stars (refined — opus's collapse + gpt's additions)

opus collapses glm's six north stars by observing that zero-copy (#1) and
stream-native sinks (#4) are the same mechanism. gpt splits pressure policy
back out and adds iopoll and conformance. The refined set, in priority order:

1. **One streaming substrate.** Multishot ingestion (`RecvMulti`/`ReadMulti`)
   into a provided-buffer ring, whose slots back `BufferLease`d JS Buffers
   directly, recycled via the command channel (the finalizer-thread
   constraint), with copy-on-pressure as the default liveness valve. This
   *is* zero-copy-to-`Buffer` *and* stream-native emission — one subsystem,
   not two north stars.
2. **Modern ring flavor by default; five flavors total.** `taskrun`
   (single-issuer + defer-taskrun) default; `sqpoll` for latency tiers; `zcrx`
   for NIC-bound receive; `iopoll` for direct-I/O file tiers; `compat`
   blocking as the fallback flavor. All five are in the crate (`setup_*` at
   `io-uring/lib.rs:334–469`).
3. **Flavor-coupled executors, isolation as a knob.** An executor owns one
   thread (or small pinned set) and drives a set of single-issuer rings; its
   poll strategy is derived from its rings' flavors. `isolation: "thread"`
   vs `"shared"` is the explicit failure-blast-radius trade.
4. **Cancellation first-class.** A `request_id` is the cancel handle;
   `AsyncCancel` by id; the registry handles the cancel/complete race from
   day one. Not a feature; a property the registry either has initially or
   must be torn apart to gain.
5. **Transparent acceleration with uniform fallback.** API-identical to
   `node:fs`/`node:net`; io_uring-accelerated where an opcode wins,
   syscall-fallback where it does not; accel-vs-fallback ratio observable per
   op. The fallback list in [`fs.md`](./fs.md) becomes a designed seam, not
   an embarrassment.
6. **`node:*` surfaces, proven by conformance.** `ferrings/net`,
   `ferrings/fs/promises`, `ferrings/fs` as explicit modules; an opt-in
   loader hook for `node:net`/`node:fs` experimentation (never silent);
   conformance tests against Node builtins as the drop-in proof.
7. **The whole opcode space is the mandate.** net and fs are reference
   domains; timer/poll/sync/process/device are named future domains on the
   same trait. The domain boundary is a public extension point — an io_uring
   SDK for Node, not two fast libraries.

## The five axes (gpt's framing, refined)

The current code collapses five axes into one worker body. The destination
keeps them independent.

### 1. Runtime — process-scoped owner of resources and lifecycle

Replaces implicit globals and hardcoded constants with explicit ledgers:
BGID allocator (retires [`BGID = 7`](../src/uring.rs#L30)), `RLIMIT_MEMLOCK`
accounted across all rings (over-subscription = startup error),
op-tag range allocator (domains claim non-colliding slices of the op byte),
fixed-file table policy, stats aggregated by runtime/executor/ring/domain/op,
capability cache where "kernel supports" ≠ "this ring currently uses," and
graceful shutdown ordering (stop sources → cancel/drain in-flight → settle JS
handles → release slots → unregister → close fds once).

### 2. Executor — drives rings; coupled to flavor (opus's correction)

An executor owns one thread (or small pinned set) and drives a set of rings
whose flavors are *compatible with that thread being their sole issuer*.
**Its poll strategy is derived from its rings' flavors:**

- all-`sqpoll` → the thread barely runs (the kernel poller does the work);
  costs a kernel thread per ring, so doesn't scale to many tiers.
- `taskrun`/mixed → the thread multiplexes rings with a single
  `submit_with_args` across the set.
- `zcrx` → its own executor (single-issuer, CQE32, NIC-bound).
- `iopoll` → its own executor (busy-polls for direct-I/O completions).

The kernel constraints that make this coupling unavoidable: defer-taskrun
*requires* single-issuer (one thread, ever, submits and reaps a given ring);
SQPOLL *brings* its own kernel thread; `attach_wq` lets rings in one executor
share the kernel async worker pool.

**`isolation` knob (opus+gpt):** `isolation: "thread"` (ring gets its own
executor — max failure isolation; admin tier) vs `isolation: "shared"` (ring
joins a shared executor — resource-isolated, failure-coupled; bulk tier).
Sharing a thread *reduces* failure isolation; that trade is the entire point
of the abstraction and must be visible, not implicit.

### 3. Ring — kernel object + registered resources, with a flavor (5 flavors)

| Flavor | Setup | Default role |
|---|---|---|
| `taskrun` (default) | `single_issuer` + `defer_taskrun`, optionally `coop_taskrun`/`taskrun_flag`/`no_sqarray` | most rings; ZCRX already proves part of this path ([`src/uring.rs:2153`](../src/uring.rs#L2153)) |
| `sqpoll` | `setup_sqpoll(idle)` [+ `setup_sqpoll_cpu`] | latency/admin tiers that can spend a kernel thread |
| `zcrx` | `taskrun` + CQE32 + NIC queue registration | hardware-bound receive |
| `iopoll` | `setup_iopoll` | direct-I/O file rings (high-throughput fs); kernel-gated, niche |
| `compat` | `IoUring::new` (plain) | fallback when modern flags fail or are disabled |

`taskrun` is the candidate default; `compat` is reached only through the same
`RingFlavor` interface and is reported. The flavor choice is the single
biggest per-ring performance decision and belongs in the type system, not in
a helper function.

### 4. Domain — pluggable behavior; net and fs are reference implementations

gpt's trait shape, with opus's `fallback` arm and cancellation hooks added:

```rust
trait Domain {
    const NAME: &'static str;
    fn tag_range(&self) -> OpRange;                    // its slice of the op byte
    fn arm_sources(&mut self, ring: &mut RingCtx) -> Result<()>;
    fn drain_commands(&mut self, ring: &mut RingCtx) -> Result<()>;
    fn dispatch(&mut self, ring: &mut RingCtx, cqe: Completion) -> Result<()>;
    fn cancel(&mut self, ring: &mut RingCtx, request_id: u64) -> Result<()>;  // opus
    fn maintain(&mut self, ring: &mut RingCtx) -> Result<()>;
    fn shutdown(&mut self, ring: &mut RingCtx, mode: ShutdownMode) -> Result<()>;
    fn fallback(&mut self, op: u8) -> FallbackKind;                            // opus
}
```

A domain never sees a ring, thread, flavor, or executor — it receives
`RingCtx` services from the runtime. Future domains (the mandate, not scope
creep): `timer` (`Timeout`/`TimeoutRemove`/`TimeoutUpdate`), `poll`
(`PollAdd`/`EpollCtl`/`EpollWait`/inotify-fd polling), `sync` (`FutexWait`/
`FutexWake`/`FutexWaitV`, for runtime internals first then `SharedArrayBuffer`-
backed JS sync), `process` (`WaitId`/pidfds), `device` (`UringCmd16`/`UringCmd80`),
`copy` (`Splice`/pipes/fixed files). If adding `timer` later requires
violating the runtime/domain seam, the seam was wrong.

### 5. JS Handle — how JS observes a request_id

Not part of the runtime; the runtime emits completions, JS handles interpret
them. Four shapes over the one Completion Bus:

| Native completion stream | JS handle | Examples |
|---|---|---|
| One completion, terminal | `Promise<T>` | `stat`, `open`, `unlink`, `close`, `fsync` |
| Ordered finite completions, terminal | `ReadableStream` / `Writable` / async iterator | `createReadStream`, `createWriteStream`, finite reads |
| Ordered unbounded until cancel/close | `EventEmitter` / `Readable` / subscription | TCP recv, inotify watch, poll bridge |
| Control stream | diagnostics handle | stats, health, capability changes |

## The central mechanism: streaming substrate + Completion Bus + BufferLease

The three are one subsystem. This is opus's central insight, developed with
gpt's concrete contracts.

### Ingestion: multishot ops (opus's correction of glm)

Stream ingestion uses **multishot ops** — `RecvMulti` (net, already in use,
[`src/uring.rs`](../src/uring.rs)) and `ReadMulti` (fs, `opcode::ReadMulti`,
`io-uring/opcode.rs:1913` — "pread(2) with multi-shot semantics," BUFFER_SELECT
+ buf_group). A single op produces a stream of completions, each handing back
a buffer id; no per-op resubmit, no userspace reorder buffer, the kernel
preserves order.

This is strictly better than glm's `IOSQE_IO_LINK` chains for streams: linked
chains fix a *count* up front (you don't know a stream's length), fail-fast
the whole chain on one error, and remove flow control. **Linked chains are
demoted to a bounded-orchestration niche** — fixed multi-step sequences where
fail-the-rest semantics match (e.g., `open`→`stat`→`read-header`). gpt's
"chain windows" hedge resolves toward opus: ReadMulti is the stream
primitive; if a windowed-linked approach is ever wanted, it is for bounded
sub-sequences, not the stream itself.

### Delivery: the Completion Bus (gpt's contract)

Every CQE becomes a structured `Completion`:

```text
Completion {
  runtime_id, ring_id, domain_id,
  request_id, sequence,           // correlation + ordering
  op, result, flags,
  payload                         // slot id for BufferLease; inline statx; etc.
}
```

The JS side keeps `Map<request_id, handle>`. One-shot Promise deletes on
first terminal; finite stream keeps until EOF/cancel; infinite stream keeps
until close. **One mechanism, four handle shapes.**

### Zero-copy: BufferLease (gpt's contract) + copy-on-pressure (opus's default)

A `BufferLease` is a JS-visible handle to bytes owned by a ring resource:

```text
BufferLease { ring_id, pool_id, slot_id, generation, len, buffer, release() }
```

`buffer` is backed directly by a pbuf slot / fixed-buffer slot / ZCRX area
when the runtime can make that safe. `generation` guards stale finalizers and
double-release (gpt invariant). `release()` returns the slot; finalizer is
the safety net.

**The finalizer-thread problem (opus's sharp insight, load-bearing).** Under
`taskrun` (single-issuer + defer-taskrun), only the ring's owning thread may
submit the re-provide SQE. But napi finalizers run on the **JS thread**. So
the finalizer *cannot* recycle the slot directly — it must enqueue "recycle
bid N" back to the worker over the existing command channel
([`src/uring.rs:4040`](../src/uring.rs#L4040)). The command channel is
therefore **welded to the zero-copy hot path**: its capacity and batching
bound how many JS Buffers can be outstanding. This is not a detail; the
buffer lifecycle and the command/source abstraction are one subsystem.

**Pressure policy (gpt's enum, opus's default).** Pure zero-copy will starve:
JS holds Buffers → slots can't recycle → the multishot op stalls for lack of
buffers (already a counter, `recv_buffer_starvation`,
[`src/uring.rs:6052`](../src/uring.rs#L6052)); GC finality is
non-deterministic and arrives *after* pressure. The honest design is
**copy-on-pressure as the default**, in an explicit per-ring pressure-policy
enum:

| Policy | Behavior | Fits |
|---|---|---|
| `copy-on-pressure` (default) | zero-copy external Buffer normally; when free slots cross low-water, copy-into-heap-Buffer and recycle slot immediately | general default; trades the copy for liveness exactly when liveness is threatened |
| `pause` | stop re-arming recv/read SQEs until leases return | admin/high tiers; streams with backpressure |
| `shed` | close/reject with a counter | bulk/lossy tiers |
| `fail` | reject the op immediately | strict-zero-copy diagnostic mode |

`copy-on-pressure` is the current copy behavior (Gap 3's cost,
[`alloc.md`](./alloc.md)) used as a pressure valve rather than the baseline.
Counters must distinguish `copiedBecauseCompat` / `copiedBecausePressure` /
`leasedZeroCopyBytes`.

## Cancellation, first-class (opus)

A Node-faithful runtime must cancel: `AbortSignal`, `stream.destroy()`,
timeout. The crate has `AsyncCancel`; ferrings uses it nowhere today; glm and
`architecture.md` mention it only for peek-routing.

**A `request_id` is the cancellation handle.** `cancel(request_id)` submits
`AsyncCancel` against the in-flight SQE (found via the domain registry); the
completion settles the handle as aborted and frees the registry entry. This
touches three layers and must be designed across them from the start —
retrofitting cancellation into a one-shot-assuming registry is exactly the
unwind try-big exists to avoid:

- **registry** — every in-flight op addressable by id and cancellable; tracks
  "cancel requested" for the cancel/complete race.
- **handle shapes** — every shape has an aborted terminal state.
- **multishot interaction** — cancel stops a stream; a one-shot cancel races
  its single completion.

Cancellation is also the substrate for timeouts (a `Timeout` op linked to the
request) and handoff-abort. The `cancel` method on the `Domain` trait (above)
is where it surfaces.

## Transparent acceleration with uniform fallback (opus+gpt)

`fs.md` documents that chmod/chown/utimes/readdir/realpath/readlink have no
io_uring opcode, and net has no TLS. A drop-in that silently can't do half of
`node:fs` is not a drop-in. The honest and *more powerful* framing:
**ferrings is a transparent acceleration layer.**

- The public surface is API-identical to `node:fs`/`node:net`.
- Each op is io_uring-accelerated where an opcode wins and **transparently
  falls back** to the syscall/libuv path where it does not.
- The capability surface reports which is which; the accel-vs-fallback ratio
  is a required per-op counter (opus's observability-as-product).
- The fallback list becomes a designed seam (`domain/fs/fallback.rs`, a
  domain's `fallback(op)` arm), not an embarrassment.

**Fallback is part of the architecture, but it is not the architecture**
(gpt). Every aggressive path has a fallback behind the same interface, with
required reporting. Silent fallback is a bug; fatal fallback can be a
user-selected policy.

## Topology dissolution (gpt)

`architecture.md` and glm put `topology/` as a layer above `runtime/`. gpt
correctly dissolves it: **handoff/routing/backpressure are net-domain
behavior** (a timer domain doesn't hand off fds; an fs domain doesn't route
by tier); **resource accounting and ring placement are runtime concerns**
(all domains use them). So:

- `domain/net/{handoff,routing,backpressure,fixed_files}` — net owns its
  topology.
- `runtime/{ledger,executor,placement}` — runtime owns cross-domain resources.

This is more honest than a topology layer. The priority-tier product is a
*net-domain deployment shape* on the runtime, not a separate architectural
concern.

## Node surface strategy (gpt+opus)

Three layers, no silent mutation:

| Surface | Purpose | Posture |
|---|---|---|
| `ferrings/runtime` | runtime construction, diagnostics, topology, capability reports | ferrings-specific API |
| `ferrings/net`, `ferrings/fs/promises`, `ferrings/fs` | Node-shaped modules over the runtime | track Node behavior; proven by conformance harness against builtins |
| optional register/loader hook | controlled shadowing of `node:net`/`node:fs` | opt-in and loud; never silent monkey-patching |

`worker_threads` are a surface and lifecycle question: the runtime is driven
by native Rust threads first, but the handle model should be proxyable to a
worker thread / transferable / observable from multiple JS isolates without
violating single-issuer rules. An executor *may* be a `worker_thread`.

## Observability as a product surface (opus+gpt)

A substrate others build domains on must be introspectable: per-ring/
executor/domain/op counters, in-flight op count and registry depth, slot
pressure and recycle latency, command-channel and handoff saturation, **and
the accelerated-vs-fallback ratio per op** (so an operator sees ferrings
silently running readdir on a syscall). `TransportStats` is already `Arc`'d
and folded into `ServerInfo` ([`src/uring.rs:814`](../src/uring.rs#L14));
generalize it. Observability is how transparent-fallback and copy-on-pressure
become *operator-visible*, which is the only way they stay honest.

## The layering (refined; topology dissolved; named runtime)

```
src/
  lib.rs
  napi/            FFI: RuntimeHandle, DomainHandle, CompletionHandle,
                   BufferLease, StatsSnapshot, CapabilityReport
  runtime/         domain-blind, ring-count-aware
    ring.rs        Ring, RingId, RingCtx, queue geometry
    flavor.rs      compat / taskrun / sqpoll / zcrx / iopoll builders
    executor.rs    N rings on M executor tasks; poll strategy from flavor
    driver.rs      flavor-keyed driver family (replaces six run_*_inner)
    op.rs          op-tag allocator, user_data packing, request ids
    completion.rs  Completion Bus + delivery batching
    command.rs     command source + eventfd (now also the recycle path)
    cancel.rs      AsyncCancel by request_id; cancel/complete race
    ledger.rs      BGID, memlock, fixed buffers, fixed files
    stats.rs       per-ring/domain/op incl. accel-vs-fallback ratio
    caps.rs        capability cache; "supported" ≠ "used"
    buffers/       provided.rs, fixed.rs, zcrx.rs, lease.rs
    zcrx/          a flavor module, not an exception
  domain/          topology-blind extension point
    mod.rs         the Domain trait (above)
    net/           listener, pool, connection, handoff, routing, backpressure
    fs/            request, builders, stream, stat, fallback
    timer/ poll/ sync/ process/ device/ copy/   (future)
```

Dependency rule, strict: `napi → domain (+ runtime); domain → runtime;
runtime → kernel`. The load-bearing invariant: **runtime compiles with zero
domains present** (tested by a synthetic no-op domain in CI). Domains never
reference each other.

## Invariants (gpt's 8 + opus's 2)

1. **A ring owns its registered resources.** pbuf slots, fixed buffers, ZCRX
   packets, fixed-file slots do not cross rings without an explicit runtime
   transfer protocol.
2. **An fd has exactly one closing owner.** Handoff has one atomic ownership
   boundary; the source never closes after transfer, the target never uses
   before receipt.
3. **A registry entry is dropped exactly once.** Completion, cancel,
   shutdown, and JS handle abandonment converge on one cleanup path.
4. **A leased slot is either live in JS or available to the kernel, never
   both.** Generation ids guard stale finalizers and double release.
5. **The fast path does not branch on inactive domains.** A runtime with only
   net loaded does not execute fs or plugin checks per packet.
6. **Backpressure is explicit at every bounded edge.** Command queues, TSFN
   queues, handoff queues, SQ/CQ depth, slot pools, JS streams — each has a
   named pause/shed/copy/fail policy.
7. **Capability reports describe active behavior.** "Supported by kernel" ≠
   "used by this ring."
8. **The runtime compiles without built-in domains.** Domain-blindness tested
   by keeping runtime types free of socket/path/Promise/facade types.
9. **No silent slot starvation** (opus). The copy-on-pressure valve and
   slot-pressure backpressure are mandatory, not optional — the price of
   attempting zero-copy at all.
10. **Fallback is invisible to the caller, visible to the operator** (opus).
    The accel-vs-fallback ratio is a required counter, not nice-to-have.

## Roadmap with kill-criteria (opus's operationalization)

Sequencing rule: **structural reversible work may stage; feature work leads
with the aggressive form and treats the fallback as a contingency. A stage is
wrong if it entrenches a design that must later be unwound.** The bold bets,
each with a pre-committed kill-criterion (the signal to retire it):

| Bet (aggressive form) | Fallback | Kill-criterion |
|---|---|---|
| `taskrun` flavor as default ring | `compat` blocking | Kernel rejects it on a target kernel, **or** it regresses the README benchmark vs `compat` (measured first — the one bet that could undermine the existing product) |
| `sqpoll` for the admin/latency tier | eventfd-woken `taskrun` | SQPOLL's kernel-thread cost outweighs the wakeup-latency win at the tier's actual load |
| `BufferLease` external buffers + copy-on-pressure default | recycled-`Vec` freelist ([`alloc.md`](./alloc.md) Gap 3.2) | copy-on-pressure valve fires on a large fraction of completions at target load (zero-copy path rarely actually taken) |
| `MsgRingSendFd` handoff (direct) | `TcpCommand::Handoff` over mpsc+eventfd | `MsgRingSendFd` not measurably cheaper than mpsc on target kernels, or its fd-table setup proves unworkable |
| N tiers as N rings on one executor (`isolation: "shared"`) | thread-per-ring (`isolation: "thread"`) | shared-executor failure-coupling unacceptable for the tier |
| `ReadMulti` streaming fs reads | sequential demand-driven reads | multishot read mis-orders or over-reads past `highWaterMark` uncontrollably |
| recycle via the command channel | dedicated lock-free bid ring back-channel | command-channel recycle bottlenecks the zero-copy hot path |
| transparent `node:fs`/`node:net` acceleration | explicit `ferrings/*` modules only | conformance harness shows unacceptable behavioral divergence from Node builtins |

Phases:

- **Phase 0 — alloc discipline + BGID allocator.** Land [`alloc.md`](./alloc.md)
  Gap 1/2 and retire `BGID = 7` in the current tree. Both preconditions for any
  second ring or higher request rate; neither entrenches anything.
- **Phase 1 — carve `runtime/` by code motion.** Pull the engine (ring, op
  packing, buffers, command channel, stats, error), ZCRX, caps. No behavior
  change.
- **Phase 2 — flavor axis + executor + driver-from-flavor + the kill-criterion
  measurement.** Make flavor first-class; default to `taskrun`; introduce the
  executor (poll strategy from flavor); collapse the six worker bodies into
  the flavor-keyed driver family. **Measure `taskrun` vs `compat` on the
  README benchmark here — this is the kill-criterion gate for the default.**
  Keystone, behavior-bearing; guard with the full transport suite. ZCRX stops
  being special here.
- **Phase 3 — the streaming substrate + Completion Bus + BufferLease +
  cancellation.** Build multishot ingestion + pbuf-ring + external `BufferLease`
  + command-channel recycle + slot-pressure backpressure + copy-on-pressure
  default + `AsyncCancel`-by-request_id, as one subsystem, before either
  domain consumes it. Retrofit net recv onto it (proves it on a known
  workload). Hardest, highest-leverage bet; everything downstream rides it.
- **Phase 4 — the `Domain` trait + net as reference.** Re-express net as a
  `Domain` (dispatch + registry + sink + fallback + cancel) with the topology
  dissolved into `domain/net/{handoff,routing,backpressure}`. Trait only
  proven once a real domain fits without special-casing.
- **Phase 5 — fs domain, streams first.** Reads/writes ride the streaming
  substrate (`ReadMulti`, zero-copy, BufferLease) from day one; one-shots use
  Promise; no-opcode ops use `fallback(op)`. `createReadStream` proves the
  runtime before fs breadth — if the architecture can't host it cleanly, it's
  the wrong architecture.
- **Phase 6 — topology + executors-as-deployment + observability.**
  `MsgRingSendFd` handoff direct; listener/pool split; per-tier executors
  with the `isolation` knob; the full observability surface incl.
  accel-vs-fallback. The priority-tier product, on the substrate.
- **Phase 7 — `node:*` surfaces + conformance + future domains.**
  `ferrings/net`/`ferrings/fs/promises`/`ferrings/fs`; conformance harness
  against Node builtins; opt-in loader hook; then `timer`/`poll`/`sync`/
  `process`/`device` as new domains proving the extension point.

Audacity front-loaded into the spine (Phases 2–3), which is correct — the
spine is what entrenches most if built timidly.

## Open architecture-gating questions

Beyond the kill-criteria, the genuinely unresolved:

- **Does the modern flavor preserve the TCP fast path?** ferrings' numbers
  come from the blocking driver; `taskrun` is best practice *in general* but
  must be proven on *this* workload. The Phase-2 kill-criterion gate.
- **Is the command channel fast enough to be the recycle path?** Welding
  recycle to the eventfd channel is elegant but puts it on the zero-copy hot
  path. If it bottlenecks, recycle needs its own lighter-weight back-channel
  (a lock-free bid ring the finalizer writes, the worker drains without an
  eventfd hop). Architecture-gating because it shapes whether BufferLease is
  viable at all.
- **One executor poll-loop across mixed flavors, or grouped by flavor class?**
  Mixing `compat` and `taskrun` on one thread may force the worse wait
  semantics on both; the executor may group rings by flavor internally.
- **`worker_threads` as executors.** Once executors exist: is a Node
  `worker_thread` an executor, with rings and registered buffers shared across
  the worker boundary? Engaged as a real option, deferred to Phase 7+.

## What this keeps from each predecessor

- From [`architecture.md`](./architecture.md): Ring/Worker/Domain split;
  op-tag/token/registry triad; phased-reorg sequencing for structural work;
  the three original invariants (failure isolation, fast path, honest caps).
- From [`arch.glm.md`](./arch.glm.md): the "io_uring runtime for Node" thesis;
  the north-star-contract framing; the pluggable-domain/opcode-space mandate;
  the `core`→`runtime` rename; the try-big-things-first posture. (glm2 reverses
  glm's IOSQE_IO_LINK-for-streams and pure-stage-3-zero-copy — both wrong, per
  opus.)
- From [`arch.opus.md`](./arch.opus.md): the streaming-substrate unification;
  `ReadMulti` over linked chains; the finalizer-thread insight; copy-on-
  pressure; flavor/executor coupling; `isolation` knob; cancellation
  first-class; transparent-acceleration reframing; observability-as-product;
  kill-criteria; the domain-blind/topology-blind invariant pair.
- From [`arch.gpt.md`](./arch.gpt.md): the five-axes framing; iopoll; the
  Completion Bus contract; `BufferLease` with generation ids; the
  pressure-policy enum; topology dissolution; the three-layer Node surface
  with no monkey-patching; "fallback is part of architecture but not the
  architecture"; the 8-invariant set; the pseudo-Rust Domain trait shape.

The bones are the same across all three; glm2's contribution is the
resolution of the tensions and the adoption of each predecessor's strongest
concrete artifact.

## Cross-references

- [`architecture.md`](./architecture.md) — the original apex; the tidy-refactor
  position.
- [`arch-review.glm.md`](./arch-review.glm.md) — the critique that motivated
  the bolder docs.
- [`arch.glm.md`](./arch.glm.md), [`arch.opus.md`](./arch.opus.md),
  [`arch.gpt.md`](./arch.gpt.md) — the three competing apexes this doc
  synthesizes.
- [`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md),
  [`alloc.md`](./alloc.md) — the reference substrate.
- [`structure.md`](./structure.md) — the source tree (needs revision against
  this layering: topology dissolves into `domain/net` + `runtime`; the flavor
  axis, executor, Completion Bus, BufferLease, and cancellation need module
  homes).
