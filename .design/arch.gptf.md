# ferrings final architecture: the io_uring runtime for Node.js

Status: advisory final synthesis. The code, kernel behavior, tests, and
measurements are authoritative. This document is the design target to build from;
the rest of `.design/` remains the history, reference substrate, and supporting
evidence.

This document synthesizes the original apex [`architecture.md`](./architecture.md),
the reference docs [`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md), and
[`alloc.md`](./alloc.md), the three v1 bold designs
[`arch.glm.md`](./arch.glm.md), [`arch.gpt.md`](./arch.gpt.md), and
[`arch.opus.md`](./arch.opus.md), the three v2 syntheses
[`arch.glm2.md`](./arch.glm2.md), [`arch.gpt2.md`](./arch.gpt2.md), and
[`arch.opus2.md`](./arch.opus2.md), and the v2 review
[`arch-review.glm2.md`](./arch-review.glm2.md).

The final position is not an average. It takes the converged architecture from
all three v2 docs, adopts the decisive mechanism corrections from
[`arch.opus2.md`](./arch.opus2.md), keeps the concrete contracts and tables from
[`arch.glm2.md`](./arch.glm2.md), and uses the substrate framing and edge
analysis from [`arch.gpt2.md`](./arch.gpt2.md).

The striking fact across the whole corpus is **convergence**: the three
round-two docs, written independently after reviewing each other's round-one
work, land on the same spine. The v1 mechanism disputes — stream primitives,
zero-copy posture, finalizer mechanics, flavor/executor orthogonality,
cancellation — are all resolved in the same direction by all three. That
convergence is treated here as settled. What remains is one derived decision
(the recycle back-channel), a set of measurement-gated open questions, and the
matter of presentation. This doc is decisive on the decision and adopts each
predecessor's strongest concrete artifact rather than averaging.

## Thesis

ferrings should become the **io_uring runtime for Node.js**: a domain-blind,
ring-count-aware runtime that hosts Node-compatible I/O surfaces over a shared
io_uring substrate.

The current TCP transport proves the idea: Node application code can benefit from
a native io_uring engine while keeping familiar JavaScript APIs. The next
architecture should not stop at "cleaner TCP plus an fs addon." It should name
the runtime already trying to exist, then let `net`, `fs`, and later domains plug
into it.

The final architecture is:

> A process-scoped Runtime owns ring flavors, executors, resource ledgers,
> completion delivery, cancellation, buffer leasing, pressure policy,
> observability, and active capability reporting. Domains such as `net` and `fs`
> plug in through op-tag ranges, cancellable registries, SQE builders, dispatch,
> sources, and fallback arms. JavaScript observes completions through Promise,
> stream, subscription, and diagnostics handles over one Completion Bus. The
> product surface is Node-compatible transparent acceleration: accelerated where
> io_uring wins, fallback where it cannot, invisible to callers and visible to
> operators.

The load-bearing invariant pair:

> **The runtime is domain-blind; domains are topology-blind.**

The runtime is not ring-count-blind. It cannot be. BGID allocation, memlock
accounting, fixed-file tables, executor placement, and statistics exist because
rings are plural. The real purity boundary is that `runtime/` compiles and tests
with no built-in domains, and a domain author does not choose threads, ring
flavors, or executor placement.

## Ground Truth From The Code

Bold architecture has to stand on actual code and kernel mechanics. These facts
shape the target design.

| Current fact | Anchor | Architectural consequence |
|---|---|---|
| The crate is mostly a NAPI surface plus one native monolith. | [`src/lib.rs`](../src/lib.rs), [`src/uring.rs`](../src/uring.rs) | Extraction should target a runtime, not a prettier monolith. |
| Running topology is one server, one worker thread, one ring. | [`start_server`](../src/uring.rs#L2327), [`start_tcp_server`](../src/uring.rs#L2607), [`IoUring::new`](../src/uring.rs#L3029) | Ring, thread, worker, and domain are fused today. |
| Plain rings use `IoUring::new`; ZCRX uses `single_issuer` and `defer_taskrun`. | [`build_zcrx_ring`](../src/uring.rs#L2153) | Modern ring setup is already shipping in one path. Generalize it. |
| The driver blocks with `submit_with_args(1, 100ms)`. | [`wait_for_completions`](../src/uring.rs#L6171) | Driver behavior is a performance axis, not a helper detail. |
| `BGID = 7` and op tags are fixed constants. | [`BGID`](../src/uring.rs#L30), [`OP_ACCEPT..OP_COMMAND`](../src/uring.rs#L31) | Multi-ring and multi-domain require allocators. |
| `user_data` is already `(op << 56) | token`. | [`pack_user_data`](../src/uring.rs#L6191), [`unpack_user_data`](../src/uring.rs#L6199) | Request ids, connection ids, stream ids, cancel ids, and slot ids fit one correlation scheme. |
| Recv copies pbuf bytes into a heap `Vec` before JS sees them. | [`consume_recv`](../src/uring.rs#L1706), [`Buffer::from`](../src/uring.rs#L4876) | The JS boundary is the structural ceiling. Kernel zero-copy alone is not enough. |
| JS sends copy into native-owned bytes before submission. | [`send`](../src/lib.rs#L451), [`queue_tcp_send`](../src/uring.rs#L5072) | Send-side zero-copy reporting must distinguish kernel pinning wins from JS/native copies. |
| JS commands use bounded mpsc plus eventfd wake. | [`enqueue_command`](../src/lib.rs#L304), [`drain_tcp_commands`](../src/uring.rs#L4040) | Command sources are reusable, but not every high-rate signal belongs on that path. |
| Provided buffer rings and fixed send pools already exist. | [`ProvidedBufferRing`](../src/uring.rs#L1461), [`FixedSendBufferPool`](../src/uring.rs#L1391) | The slab substrate exists; the problem is ownership and lifetime across JS. |
| The io-uring crate exposes future primitives. | `io-uring` 0.7.12 | `ReadMulti`, `MsgRingSendFd`, `AsyncCancel`, `Timeout`, `PollAdd`, `EpollCtl`, `Futex*`, `WaitId`, `Splice`, and ring setup flags are in scope. |
| **napi finalizers run on the JS thread**, not the ring's owning executor thread. | napi 3.9.4, `napi_create_external_arraybuffer` (napi8) | Under single-issuer rings, a finalizer *cannot* recycle a ring slot directly — recycle must hand back to the owning executor. This single fact welds the buffer lifecycle to the dedicated recycle-ring design. |

## The Convergent Architecture

The current code fuses five axes into one worker body. The destination keeps them
separate.

1. **Runtime**: process-scoped owner of rings, resources, lifecycle, capability
   state, observability, completion routing, and cancellation. Domain-blind,
   ring-count-aware.
2. **Executor**: owns the thread or pinned thread set that drives compatible
   rings. This is the missing concept between "worker" and "ring." It is where
   failure isolation, thread count, and wait discipline are traded explicitly.
3. **Ring**: a kernel `io_uring` plus registered resources. Flavor is a
   first-class axis, not a boolean option.
4. **Domain**: pluggable behavior: op-tag range, registry, sources, SQE builders,
   dispatch, cancellation, fallback, stats. `net` and `fs` are reference domains,
   not the boundary of ambition.
5. **JS Handle**: how JavaScript observes a native `request_id`: Promise, stream,
   subscription, or diagnostics. The handle is not the native domain.

This is a plane model, not a layer cake. Domains plug sideways into the runtime.
JS surfaces sit above. The kernel sits below. Topology is not a separate layer:
runtime owns placement and resources; `domain/net` owns socket-specific routing
and handoff policy.

## The Five Axes

### Runtime

`runtime/` replaces implicit globals and hardcoded assumptions with explicit
process-scoped ledgers and lifecycle rules.

Runtime responsibilities:

- Allocate ring ids and own ring lifecycle.
- Allocate BGIDs instead of using [`BGID = 7`](../src/uring.rs#L30).
- Account `RLIMIT_MEMLOCK` across provided buffers, fixed buffers, ZCRX areas,
  and future fs pools. Over-subscription should be a startup error or explicit
  downgrade, not a runtime surprise.
- Allocate op-tag ranges so domains do not collide in the top byte of
  `user_data`.
- Generate request ids and route completions by request id.
- Own fixed-file table policy: disabled, per-ring, or installed during handoff.
- Own the Completion Bus and batching to JS.
- Route cancellation to the domain registry and ring owner.
- Aggregate stats by runtime, executor, ring, domain, op, JS surface, fallback
  path, and pressure state.
- Cache capability probes and distinguish kernel support from active behavior.
- Own graceful shutdown ordering: stop sources, cancel or drain in-flight work,
  settle JS handles, release slots, unregister resources, close fds exactly once.

The runtime must compile and test with a synthetic no-op domain and no built-in
`net` or `fs` domain present.

### Executor

An executor owns one thread or a small pinned set and drives rings whose wait
discipline is compatible with that ownership. This is more precise than "N rings
on M threads."

Kernel constraints force the coupling:

- `defer_taskrun` requires `single_issuer`. A single-issuer ring is submitted to
  and reaped from by one userspace owner. One thread may own many such rings; one
  ring must not migrate across arbitrary threads.
- SQPOLL already spends a kernel poll thread. It lowers userspace wake cost but
  is not free for every tier.
- ZCRX is tied to CQE32 and NIC queue registration, so it is likely dedicated.
- IOPOLL is busy-poll storage behavior and should not be mixed casually with
  ordinary network rings.
- `attach_wq` can share kernel async workers across rings as runtime policy.

Executor placement rule:

> Place rings into executors by compatible wait-discipline class. Mixing classes
> is allowed only by deliberate policy, with the dominant strategy and downgrade
> reported.

Isolation is an explicit knob:

| Isolation mode | Meaning | Typical use |
|---|---|---|
| `thread` | A ring or critical ring set gets its own executor thread. | Admin/control plane, ZCRX, tiers requiring failure isolation. |
| `shared` | One executor owns several compatible rings. | Mostly idle tiers, bulk traffic, resource-isolated but failure-coupled groups. |

Sharing an executor preserves resource isolation but reduces failure isolation: a
panic in that executor can take every ring it drives. That trade is the point of
the abstraction and must be visible in diagnostics.

### Ring

Ring flavor is requested and active state. Every ring reports requested flavor,
active flavor, setup flags, probe result, and downgrade reason.

| Flavor | Setup | Role | Fallback |
|---|---|---|---|
| `taskrun` | `single_issuer` + `defer_taskrun`, optionally `coop_taskrun`, `taskrun_flag`, `no_sqarray` | Default candidate for normal rings. ZCRX already proves part of this path. | `compat` if unsupported or benchmark-regressing. |
| `sqpoll` | `setup_sqpoll(idle)`, optional CPU affinity | Latency/admin tiers or high-frequency small I/O that can spend a kernel thread. | `taskrun` or `compat`. |
| `zcrx` | `taskrun` base + CQE32 + NIC queue registration | Hardware-bound zero-copy receive. | Provided-buffer receive. |
| `iopoll` | `setup_iopoll` | Direct-I/O file rings for specialized storage workloads. | `taskrun` or `compat` fs ring. |
| `compat` | `IoUring::new` | Broad fallback and benchmark baseline. | None. |

The driver becomes a family keyed by flavor. "ZCRX is special" dissolves: ZCRX
is the most aggressive flavor, not an exception hidden beside the plain path.

### Domain

A domain describes behavior. The runtime maps that behavior onto rings and
executors.

Domain responsibilities:

- Claim an op-tag range.
- Maintain a cancellable registry keyed by request id, connection id, slot id, or
  another token.
- Build SQEs for its operations.
- Arm work sources.
- Drain domain commands.
- Dispatch CQEs by op tag and token.
- Emit structured completions onto the Completion Bus.
- Define fallback behavior for operations without an io_uring path.
- Provide stats labels and domain diagnostics.
- Participate in shutdown with exactly-once cleanup.

Trait shape:

```rust
trait Domain {
    const NAME: &'static str;

    fn tag_range(&self) -> OpRange;
    fn arm_sources(&mut self, ctx: &mut DomainCtx) -> Result<()>;
    fn drain_commands(&mut self, ctx: &mut DomainCtx) -> Result<()>;
    fn dispatch(&mut self, ctx: &mut DomainCtx, cqe: Completion) -> Result<()>;
    fn cancel(&mut self, ctx: &mut DomainCtx, request_id: u64) -> Result<()>;
    fn maintain(&mut self, ctx: &mut DomainCtx) -> Result<()>;
    fn shutdown(&mut self, ctx: &mut DomainCtx, mode: ShutdownMode) -> Result<()>;
    fn fallback(&mut self, op: u8) -> FallbackKind;
}
```

`DomainCtx` is a runtime service object for submission, capability checks,
completion emission, lease issuance, cancellation, and stats. A domain may use
the services of the current ring owner, but it does not choose ring placement,
thread ownership, flavor, or executor topology.

Reference domains:

- `net`: listeners, pools, connections, accept/recv/send, handoff, routing,
  backpressure, fixed-response HTTP, native echo.
- `fs`: file requests, metadata ops, read/write streams, fallbacks, file handles,
  fixed-buffer file I/O, stat translation.

Future domains are not scope creep; they are constraints on the seam:

| Domain | io_uring primitives | Direction |
|---|---|---|
| `timer` | `Timeout`, `TimeoutRemove`, `TimeoutUpdate`, linked timeouts | deadlines, timers/promises, request timeout substrate |
| `poll` / `watch` | `PollAdd`, `PollRemove`, `EpollCtl`, `EpollWait`, inotify fd polling | legacy fd bridge, `fs.watch`, app-owned fd readiness |
| `sync` | `FutexWait`, `FutexWake`, `FutexWaitV` | runtime internals first, later `SharedArrayBuffer`-backed coordination |
| `process` | `WaitId`, pidfds where available | child-process wait integration |
| `device` | `UringCmd16`, `UringCmd80` | opt-in device/plugin domains |
| `copy` | `Splice`, pipes, fixed files | zero-copy file/socket movement |

If adding `timer` later requires violating the runtime/domain boundary, the
boundary was wrong.

### JS Handle

The runtime emits completions. JavaScript handles interpret completions.

| Native completion stream | JS handle | Examples |
|---|---|---|
| One completion, terminal | `Promise<T>` | `stat`, `open`, `unlink`, `close`, `fsync` |
| Ordered finite completions, terminal | `Readable`, `Writable`, `ReadableStream`, async iterator | `createReadStream`, `createWriteStream`, finite read/write windows |
| Ordered unbounded until cancel or close | `EventEmitter`, `Readable`, subscription | TCP recv, inotify watch, poll bridge |
| Control stream | diagnostics handle | stats, health, capability changes |

This prevents the runtime from caring whether JS wants a Promise or stream. The
runtime emits request-id-correlated completions; JS handle maps decide settlement.

## Central Substrate

Streaming, zero-copy, recycle, command sources, cancellation, and backpressure
are **one subsystem, not five concerns**. Treating them separately is how the
earlier designs produced wrong answers: each predecessor split "zero-copy to JS
`Buffer`" and "stream-native emission" into two north stars, when they are the
same mechanism. The substrate unifies them into one spine; every domain
downstream rides it.

```mermaid
flowchart LR
    subgraph sources["ingestion (op sources)"]
        MS["multishot op<br/>RecvMulti / ReadMulti<br/>(byte ingestion)"]
        OS["windowed IO_LINK<br/>(ordered op sequences)"]
        SH["one-shot op"]
    end

    subgraph bus["Completion Bus"]
        C["Completion&#123;request_id, sequence, op,<br/>result, flags, payload&#125;"]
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

The diagram is the spine of the runtime. Read it left-to-right as the forward
data path, and note the two back-edges (`release`/`finalizer` and `cancel`)
that close the lifecycle through the recycle ring. The subsections below unpack
each piece.

### Two Jobs, Two Mechanisms

The v1 docs each picked a different wrong-or-partial stream primitive by
conflating two genuinely different jobs: unbounded linked chains, windowed
chains, multishot-for-everything. Naming the distinction dissolves the muddle
that produced three different wrong answers. There are two different jobs that
look like "streams" but require different kernel mechanisms:

| Job | Correct mechanism | Why |
|---|---|---|
| Byte ingestion: recv and file read, indefinite length, demand-driven | Multishot op into a registered buffer pool: `RecvMulti` / `RecvMultiBundle` for net, `ReadMulti` for fs where available | One SQE produces ordered completions, each with a buffer id. Flow control is buffer availability and JS demand. |
| Ordered op sequences: do A then B then C, bounded fail-the-rest semantics | Windowed `IO_LINK` chains | The chain length is known or windowed, and fail-the-rest semantics match the operation. |

`IO_LINK` is not the primary stream engine. It is correct for bounded sequences:
write then `fsync`, `open` then stat header, `Splice` windows, durable write
paths, or fixed read-ahead windows. It is wrong for indefinite byte ingestion
because it fixes a count up front and fails the whole chain on one error.

`createReadStream` should prove multishot `ReadMulti` plus BufferLease. A durable
write path may use windowed `IO_LINK`.

### Completion Bus

Every CQE becomes a structured completion:

```text
Completion {
  runtime_id,
  executor_id,
  ring_id,
  domain_id,
  request_id,
  sequence,
  op,
  result,
  flags,
  payload,
}
```

Payloads include slot ids for leases, inline `statx` data, fd results, error
metadata, fallback metadata, or diagnostics deltas.

The JS side keeps `Map<request_id, handle>`. A one-shot Promise deletes the map
entry on first terminal completion. A finite stream keeps it until EOF, close,
abort, destroy, or error. An infinite stream keeps it until close or cancel. A
diagnostics subscription keeps it until unsubscribe.

The existing stringly `TcpEvent` facade can remain as compatibility JS, but the
native bus should use numeric op/discriminators and typed payloads.

### BufferLease

`BufferLease` is the stable JS-visible contract for bytes owned by runtime
resources.

```text
BufferLease {
  runtime_id,
  ring_id,
  pool_id,
  slot_id,
  generation,
  len,
  mode: zero_copy | copy,
  buffer,
  release(),
}
```

The backing may be a provided-buffer slot, fixed-buffer slot, ZCRX packet area,
or heap copy. The interface stays stable when the mode changes.

Rules:

- Cooperative JS calls `release()` when stream machinery or user code is done.
- Finalizers are the safety net, not the hot path.
- `release()` and finalizers never mutate ring state directly.
- The generation id prevents stale finalizers and double release.
- A leased slot is live in JS or available to the kernel, never both.

### Dedicated Recycle Ring

The recycle path is not an open bet. It is a derived consequence of
BufferLease, generation guards, and single-issuer ownership.

NAPI finalizers run on the JS thread. Under `taskrun` and ZCRX, the ring is
single-issuer: only the owning executor thread may submit the re-provide SQE.
Therefore a finalizer or JS `release()` cannot recycle a slot directly.

Recycle path:

```text
multishot completion
  -> executor issues BufferLease(slot, generation)
  -> JS consumes buffer
  -> release()/finalizer writes (pool_id, slot_id, generation)
     to a per-ring lock-free MPSC recycle ring
  -> owning executor drains recycle ring
  -> executor validates generation
  -> executor re-provides the slot to the kernel
```

```mermaid
flowchart TD
    COMP["multishot completion<br/>(owning executor)"]
    ISSUE["executor issues<br/>BufferLease(slot, generation)"]
    JS["JS consumes buffer"]
    REL["release() / finalizer<br/>(JS thread)"]
    RR["per-ring recycle ring<br/>(lock-free MPSC)"]
    VAL["executor drains +<br/>validates generation"]
    STALE{"generation<br/>still current?"}
    REPROV["re-provide slot<br/>to kernel pbuf-ring"]
    DROP["no-op: stale finalizer<br/>or double release"]

    COMP --> ISSUE --> JS --> REL --> RR
    RR -.->|"drained each tick<br/>by owning executor"| VAL --> STALE
    STALE -->|"yes"| REPROV
    STALE -->|"no (force-reclaimed / cancelled)"| DROP
```

The recycle back-channel is **a derived consequence of BufferLease + generation
+ single-issuer ownership, not a bold bet to attempt against a command-channel
alternative.** Three reasons the command channel is the wrong shape, not merely
an unproven one:

1. **Recycle is a different traffic class.** Recycle writes are high-rate,
   fixed-size, allocation-free slot-id writes — nothing like a send/close
   command. Welding them onto the command channel inherits wakeup and batching
   costs designed for a different traffic profile.
2. **It is the natural home for the generation guard.** The recycle ring is
   where stale-finalizer and double-release detection happens; making it a
   dedicated structure makes the BufferLease safety story mechanical rather
   than aspirational.
3. **The try-big posture is misapplied here.** try-big exists to front-load
   *audacious destination-shaping bets* (modern flavor default, zero-copy
   `Buffer`, `MsgRingSendFd`). The recycle back-channel is hot-path plumbing
   where the "safe" default (command channel) is genuinely the wrong shape.
   Treating it as a bet inverts the cost of unwinding: build
   command-channel-recycle first and a bottleneck touches the BufferLease
   contract, the finalizer wiring, and the command source abstraction — exactly
   the entrenchment try-big exists to avoid.

The recycle ring is also the natural home for the generation check. If shutdown,
cancel, or destroy force-reclaims a slot and bumps its generation, a stale
finalizer with the old generation becomes a no-op.

If the dedicated recycle ring adds unacceptable recycle latency under load, the
fallback is not the general command channel. The fallback is to fuse recycle
drain more tightly with the CQ drain or use a lighter per-executor structure
behind the same BufferLease contract.

### Copy-On-Pressure

Pure zero-copy is not robust enough as the general default. JS can hold buffers
longer than the ring can tolerate; V8 finalization is non-deterministic and
arrives after pressure has already built. The default policy is therefore
zero-copy normally, copy-on-pressure for liveness.

| Policy | Behavior | Fits |
|---|---|---|
| `copy-on-pressure` | Deliver zero-copy leases while healthy; when free slots cross a low-water mark, copy this completion into a heap Buffer and recycle the slot immediately. | General default. Preserves liveness without making copies the baseline. |
| `pause` | Stop re-arming recv/read or stop re-providing slots until leases return. | Admin/high tiers, strict stream backpressure. |
| `shed` | Close or reject with a counter. | Bulk/lossy tiers. |
| `fail` | Reject the operation immediately. | Strict zero-copy diagnostics or tests. |

Counters must distinguish at least:

- `leasedZeroCopyBytes`
- `copiedBecausePressure`
- `copiedBecauseCompat`
- `copiedBecauseFallback`
- `slotStarvationCount`
- `finalizerRecycleCount`
- `explicitReleaseCount`

Copy-on-pressure is not surrender. It is the pressure valve that lets zero-copy
be the normal path without making liveness depend on perfect consumers.

### Command Source

The command source is still load-bearing, but it is not the BufferLease recycle
path.

It carries:

- JS sends and closes.
- `AbortSignal`, `destroy()`, explicit cancel, and timeout commands.
- Handoff fallback when `MsgRingSendFd` is unavailable.
- Runtime diagnostics commands.
- Control-plane configuration and shutdown signals.

Command capacity, batching, and wake strategy are still hot-path design concerns.
A full command queue is a policy decision, not an accidental drop.

### Backpressure

Every bounded edge has an explicit policy. Silent drops are bugs except for
explicitly droppable diagnostics.

| Edge | Examples | Policies |
|---|---|---|
| Ring slots | pbuf slots, fixed read buffers, ZCRX packets | pause, copy-on-pressure, shed, fail |
| Recycle ring | lease release/finalizer slot returns | batch, drain-inline, force pressure, count stale generations |
| SQ/CQ depth | too many in-flight ops or completions | pause source, batch, reject, resize by configuration |
| Command source | sends, cancels, control messages | pause producer, reject non-critical commands, count saturation |
| Handoff | listener to pool | pause accept, shed fd with close, degrade tier |
| JS completion queue | TSFN or future completion bridge | batch, pause native source, shed diagnostics only |
| Stream demand | `highWaterMark`, async iterator pull | pause read/recv, resume on demand |
| Fallback worker path | syscall/libuv fallback jobs | bound queue, reject, spill by policy, report latency |

A full handoff queue is never a harmless drop because it can leak or double-own an
fd. A full recycle ring is never invisible because it can starve ingestion.

## Cancellation

Cancellation is a first-class lifecycle property, not a later feature.

Node-faithful APIs cancel: `AbortSignal` in `fs/promises`, `stream.destroy()`,
request timeouts, connection close, and process shutdown. Retrofitting
cancellation into a registry that assumed one-shot completion is exactly the kind
of unwind this architecture avoids.

Rules:

- A `request_id` is the cancellation handle.
- `cancel(request_id)` submits `AsyncCancel` against the in-flight SQE when one
  exists.
- The domain registry tracks cancel-requested, completed, cancel-completed, and
  abandoned states.
- Completion, cancel, shutdown, timeout, and JS handle abandonment converge on one
  cleanup path.
- Cancellation bumps relevant lease generations so late finalizers or late
  completions no-op safely.
- Every JS handle shape has an aborted terminal state.
- Multishot cancellation terminates the stream and releases outstanding slot
  ownership through the same cleanup machinery.

Timeouts are built from the same lifecycle. A `Timeout` op can be linked to or
associated with a request; timeout completion triggers `cancel(request_id)`. The
future timer domain should become the shared deadline substrate for all domains.

## Net Domain

The net domain must preserve the current single-ring TCP fast path while becoming
a runtime domain.

Target responsibilities:

- Keep the single-ring path as the benchmark-protected baseline.
- Model accept and recv as sources over the central substrate.
- Keep existing `TcpEvent` compatibility at the JS facade while using typed
  completions internally.
- Maintain connection registry state: fd, connection id, optional fixed fd,
  tier, receive lease state, send queue, active send, close state.
- Support listener/pool split as a topology option, not a mandatory cost for
  simple servers.
- Attempt `MsgRingSendFd` handoff and fixed-file tables first; use mpsc+eventfd
  as a counted fallback behind the same ownership API.
- Start routing with listener-bound and source-address rules. Peek-then-handoff
  needs cancellation machinery first.
- Expose per-tier isolation mode, flavor, buffer budget, handoff policy,
  backpressure policy, and fallback behavior.

fd invariants are non-negotiable:

- An fd has exactly one closing owner.
- Handoff has one atomic ownership boundary.
- The source never closes after transfer.
- The target never uses before receipt.

## Fs Domain

The fs domain should prove the runtime substrate, not start as a bag of one-shot
promises.

First proof must include a stream. `stat` proves request correlation;
`createReadStream` proves multishot ingestion, BufferLease, Completion Bus,
backpressure, cancellation, and fallback policy.

Target surface:

| Category | io_uring path | Fallback |
|---|---|---|
| Metadata | `Statx`, `OpenAt`/`OpenAt2`, `Close`, `Fsync`, `Ftruncate`, `Fallocate` | syscall/libuv path where semantics require it |
| Namespace | `UnlinkAt`, `RenameAt`, `MkDirAt`, `LinkAt`, `SymlinkAt` | syscall fallback for gaps |
| Read streams | `ReadMulti` with buffer selection first; `ReadFixed` or sequential demand reads as fallback | sequential reads or libuv/syscall path |
| Write streams | `Write`, `WriteFixed`, bounded write windows, optional linked `Fsync` | fallback write path |
| Copy | `Splice` where possible | read/write loop |
| xattr | `GetXattr`, `FGetXattr`, `SetXattr`, `FSetXattr` | syscall fallback for list/remove gaps |
| No direct opcode | chmod, chown, utimes, readdir, realpath, readlink, listxattr, removexattr, watch | designed fallback arm |

Fs domain responsibilities:

- Request slab for path CStrings, output structs, fixed-buffer leases, offsets,
  stream windows, cancellation state, and fallback state.
- File-handle registry with fd ownership and optional fixed-file slot ownership.
- Promise handle for one-shots.
- Finite stream handle for reads/writes.
- Transparent fallback with per-op accelerated-vs-fallback counters.
- Node-compatible error and option semantics where the public surface claims
  compatibility.

## Transparent Acceleration

"Drop-in" cannot mean "only the operations io_uring accelerates." Node's `fs`
and `net` surfaces include operations without direct io_uring wins, and `net` has
TLS behavior ferrings does not implement today.

The product model is transparent acceleration:

- The caller gets Node-compatible behavior where ferrings claims compatibility.
- The runtime chooses an io_uring path when available and beneficial.
- The domain falls back to syscall/libuv-style behavior when no opcode exists,
  when the kernel rejects a feature, or when semantics require fallback.
- Fallback is invisible to callers and visible to operators.
- Fatal fallback is allowed only as an explicit user policy.

Silent fallback is a bug. Fallback is part of the architecture, but it is not the
architecture.

## Topology Dissolution

There should not be a standalone `topology/` layer that everything depends on.
The earlier layer cake mis-modeled the problem.

Split topology concerns by ownership:

- Runtime owns cross-domain placement, ledgers, ring ids, executors, fixed-file
  table policy, memlock, capability state, and handoff primitives.
- `domain/net` owns socket-specific routing and policy: listener-bound routing,
  source-address rules, peek routing, accept pause, shed/close behavior, pool
  selection, and connection handoff semantics.
- Other domains use runtime placement and resources but do not inherit net's
  routing model. A timer domain does not hand off fds. An fs domain does not
  route by source address.

This makes priority-tier networking a net-domain deployment shape on the runtime,
not a universal architectural layer.

## Observability As Runtime API

`ServerInfo` counters are not enough for a runtime. Observability is the product
surface that keeps fallback, pressure valves, and downgrade policy honest.

Required diagnostics:

- Runtime, executor, ring, domain, op, and JS handle counters.
- Requested vs active ring flavor, setup flags, probe errors, downgrade reasons.
- Kernel support vs active use for each feature.
- Memlock budget, BGID allocation, fixed-buffer pools, pbuf rings, ZCRX areas,
  fixed-file table usage.
- Buffer slot pressure, lease lifetime, recycle latency, stale generation drops,
  finalizer recycle count, explicit release count.
- Copy-on-pressure counts by reason.
- Command source depth, recycle ring depth, TSFN/completion queue depth.
- Cancellation requested, cancellation won race, completion won race, cancel
  failures, abandoned handles.
- Handoff attempts, handoff mode, handoff latency, rejected/shed handoffs.
- Accelerated vs fallback ratio per operation.
- Fallback latency, fallback queue depth, and fallback errors.
- Fast-path benchmark guard counters for net-only runtimes.

Operators should be able to answer: which path is active, why did it downgrade,
where is pressure building, and which operations are actually accelerated.

## Node Surface Strategy

Three surfaces, no silent mutation:

| Surface | Purpose | Posture |
|---|---|---|
| `ferrings/runtime` | Runtime construction, diagnostics, topology/deployment config, capability reports | ferrings-specific API |
| `ferrings/net`, `ferrings/fs/promises`, `ferrings/fs` | Node-shaped modules backed by the runtime | Track Node behavior, proven by conformance harness |
| Optional register/loader hook | Controlled shadowing of `node:net` or `node:fs` | Opt-in and loud; never silent monkey-patching |

The proof of compatibility is a conformance harness that runs selected Node
builtin scenarios against both Node and ferrings surfaces.

`worker_threads` remain a real integration option but not a premise. Native Rust
threads can drive the first runtime. The handle model should still be proxyable
to a worker thread, transferable where safe, and observable from multiple JS
isolates without violating single-issuer ownership.

## Source Shape

Target source tree:

```text
src/
  lib.rs

  napi/
    mod.rs
    runtime.rs          // RuntimeHandle, diagnostics, deployment config
    net.rs              // Node-shaped net surface and TCP compatibility facade
    fs.rs               // fs/promises, fs streams, FileHandle
    handles.rs          // Promise, stream, subscription, diagnostics handle glue
    completion.rs       // TSFN bridge and JS handle map integration
    buffer.rs           // BufferLease, release/finalizer bridge
    options.rs
    info.rs
    caps.rs

  runtime/
    mod.rs
    ring.rs             // RingId, RingCtx, queue geometry, lifecycle
    flavor.rs           // taskrun, sqpoll, zcrx, iopoll, compat builders
    executor.rs         // placement by wait discipline, isolation knob
    driver.rs           // flavor-derived driver family
    op.rs               // op ranges, user_data packing, request ids
    registry.rs         // common cancellable registry contracts
    completion.rs       // Completion Bus and batching
    stream.rs           // multishot ingestion and demand coordination
    command.rs          // sends, cancels, control commands, handoff fallback
    recycle.rs          // per-ring lock-free slot-return ring
    cancel.rs           // AsyncCancel, cancel/complete race, generation bump
    ledger.rs           // BGID, memlock, fixed buffers, fixed files
    stats.rs            // per-runtime/executor/ring/domain/op metrics
    caps.rs             // kernel and active-path capability matrix
    buffers/
      mod.rs
      provided.rs
      fixed.rs
      zcrx.rs
      lease.rs
    zcrx/
      abi.rs
      region.rs
      registration.rs
      probe.rs

  domain/
    mod.rs              // Domain trait and no-op test domain
    net/
      mod.rs
      listener.rs
      pool.rs
      connection.rs
      handoff.rs
      routing.rs
      backpressure.rs
      http.rs
      echo.rs
    fs/
      mod.rs
      request.rs
      builders.rs
      stream.rs
      stat.rs
      fallback.rs
    timer/
    poll/
    sync/
    process/
    device/
    copy/
```

Dependency rule:

```text
napi     -> domain + runtime primitives
domain   -> runtime
runtime  -> io-uring crate + libc + kernel-facing helpers
```

Domains do not reference each other. Runtime does not reference socket, path,
Promise, facade, or Node surface types.

## Invariants

These are stricter than the directory layout.

1. **Runtime is domain-blind and ring-count-aware.** It owns ring sets and
   resources without knowing TCP from fs from futex.
2. **Domains are topology-blind.** They describe behavior and policy; runtime
   placement maps them to rings and executors.
3. **The runtime compiles without built-in domains.** A synthetic no-op domain in
   tests proves the seam.
4. **A ring owns its registered resources.** pbuf slots, fixed buffers, ZCRX
   packets, and fixed-file slots do not cross rings without an explicit runtime
   transfer protocol.
5. **An fd has exactly one closing owner.** Handoff has one atomic ownership
   boundary; source never closes after transfer, target never uses before receipt.
6. **A registry entry is dropped exactly once.** Completion, cancel, shutdown,
   timeout, and JS handle abandonment converge on one cleanup path.
7. **A leased slot is live in JS or available to the kernel, never both.** The
   generation guard on the recycle ring enforces this mechanically.
8. **No silent slot starvation.** Copy-on-pressure and slot-pressure backpressure
   are mandatory, not optional.
9. **The fast path does not branch on inactive domains.** A net-only runtime does
   not execute fs, timer, or plugin checks per packet.
10. **Backpressure is explicit at every bounded edge.** Each edge has named
    pause, shed, copy, fail, reject, or batch behavior.
11. **Capability reports describe active behavior.** Kernel-supported and
    currently-used are different facts.
12. **Fallback is invisible to callers and visible to operators.** Accelerated vs
    fallback ratios are required counters.
13. **Failure isolation is an executor policy, not a free property.** Shared
    executors are resource-isolated but failure-coupled.
14. **The current TCP fast path remains benchmark-protected.** Modern flavor,
    domain extraction, BufferLease, and completion bus changes must not silently
    regress the README path.

## Roadmap

Sequencing rule:

> Structural, reversible work may stage. Feature work leads with the aggressive
> form and treats fallback as contingency. A stage is wrong if it entrenches a
> design that must later be unwound.

The plan uses vertical cuts where possible: prove the whole stack on one path
instead of creating safe intermediate APIs that become load-bearing.

1. **Allocation discipline and allocators in place.** Reuse completion drain
   buffers, replace internal string event discriminators with numeric ones,
   introduce BGID allocation, and add memlock accounting in the current tree.
2. **Runtime spine by code motion.** Move op packing, ring setup, buffers, stats,
   errors, command wake, probes, and ZCRX support into `runtime/` modules without
   changing behavior.
3. **Flavor axis and executor.** Make ring flavor first-class, attempt `taskrun`
   as the default candidate, keep `compat` as measured fallback, introduce
   executor placement by wait-discipline class, and collapse duplicated worker
   bodies into a flavor-keyed driver family.
4. **Current TCP as a domain, public API unchanged.** Port net onto `Domain` plus
   Completion Bus while preserving `createTcpServer`, raw TCP APIs, and README
   benchmark behavior. Compatibility JS may still emit `eventType`; native internals
   should not.
5. **BufferLease spike on recv.** Implement pbuf-slot external Buffers,
   generation guards, `release()` plus finalizer, dedicated recycle ring,
   copy-on-pressure, and slot-pressure policy. Prove it on the known net recv path.
6. **Cancellation through the lifecycle.** Add cancellable registries and
   `AsyncCancel` by request id for one-shots and multishot streams. Wire
   `AbortSignal`, `destroy()`, timeout, close, and shutdown into one cleanup path.
7. **MsgRing handoff spike.** Attempt `MsgRingSendFd` with fixed-file support
   behind a `Handoff` interface. mpsc+eventfd remains the counted fallback behind
   the same ownership API.
8. **Fs stream before fs breadth.** Prove `stat`, `open`, `createReadStream`
   (`ReadMulti` plus BufferLease where viable), `write`, and `close` through the
   request slab, Completion Bus, cancellation, and fallback arms. If
   `createReadStream` does not fit cleanly, the architecture is wrong.
9. **Node-shaped surfaces and conformance.** Add `ferrings/fs/promises`,
   `ferrings/fs`, and `ferrings/net` over the same domains, then run selected
   Node-builtin scenarios against both builtins and ferrings.
10. **Executor multiplexing and priority tiers.** Drive several compatible idle
    rings from one executor to prove isolation does not require idle thread count.
    Keep `isolation: "thread"` for critical tiers.
11. **Future domains.** Add timer, poll/watch, sync, process, device, and copy
    domains as proofs of the extension point after net and fs validate the seam.

## Bold Bets And Kill Criteria

Every aggressive path has a fallback behind the same interface and required
reporting. Silent fallback is a bug.

| Bet | First attempt | Fallback | Kill criterion | Required reporting |
|---|---|---|---|---|
| Modern ring default | `taskrun`: `single_issuer` + `defer_taskrun` for normal rings | `compat` | Kernel rejects it on target kernels or README benchmark path regresses materially. | requested flavor, active flavor, downgrade reason, benchmark gate |
| SQPOLL tier | Admin/high tier SQPOLL with explicit CPU budget | `taskrun` or `compat` | Latency win does not justify kernel-thread cost. | SQPOLL active, kernel thread cost, latency delta |
| IOPOLL fs ring | Direct-I/O storage ring for specialized workloads | `taskrun`/`compat` fs ring | Workload or filesystem does not benefit, or setup constraints are too narrow. | active flavor, direct-I/O eligibility, fallback count |
| Multishot fs streams | `ReadMulti` with buffer selection | sequential demand reads or `ReadFixed` windows | Unsupported, mis-orders, over-reads beyond demand, or performs worse. | read mode, highWaterMark pressure, fallback reason |
| BufferLease zero-copy | external Buffer over ring slot with generation guard | copy-backed lease or recycled-`Vec` freelist | Copy-on-pressure dominates at target load, or lease/recycle overhead exceeds copy baseline. | zero-copy bytes, copied bytes by reason, lease lifetime, recycle latency |
| Dedicated recycle ring | per-ring lock-free MPSC drained by owning executor | tighter CQ-drain fusion or lighter per-executor structure | Adds unacceptable recycle latency under load. | recycle depth, drain latency, stale generation drops |
| MsgRing handoff | `MsgRingSendFd` with fixed-file support | mpsc+eventfd handoff | Not available, not cheaper enough, or fd-table setup proves unworkable. | handoff mode, latency, failure reason, fd ownership counters |
| Shared executor tiers | multiple compatible rings per executor | `isolation: "thread"` | Failure blast radius or scheduling contention is unacceptable. | isolation mode, executor ring set, contention, panic blast radius |
| Transparent fallback | API-compatible fallback per op | explicit unsupported operation | Semantics cannot match Node closely enough for the claimed surface. | accelerated-vs-fallback ratio, fallback latency, conformance failures |
| Optional loader hook | loud opt-in builtin shadowing | explicit `ferrings/*` modules only | Behavioral divergence or operational surprise is unacceptable. | loader active, overridden modules, compatibility status |

## Design Alternatives We Turned Away From

These are promising design directions that were weighed and declined. Each was genuinely attractive on its merits; each has a fatal flaw that makes it the wrong shape for this runtime. They are recorded so the reasoning is auditable and so a future change of heart can start from the argument rather than rediscovering it. Origin cites the legacy document where the alternative lived; the evaluation itself is on merits.

### Streaming and data flow

| Alternative considered | Why it was tempting | Why we turn away | What we do instead | Origin |
|---|---|---|---|---|
| Unbounded `IOSQE_IO_LINK` chains as the stream engine | The kernel enforces in-order completion and fail-the-rest atomicity for a submitted chain at no userspace cost; a single submit expresses a whole sequence of dependent ops; no reorder buffer or per-chunk bookkeeping; the flag is already in the crate. | A chain's length is fixed at submit time, but a read/recv stream's length is unknowable and potentially unbounded — you must either guess a window and resubmit (reintroducing the bookkeeping) or commit to an unbounded chain. Unbounded chains carry fail-the-rest semantics: one error aborts every subsequent SQE, which is wrong for a long-lived stream where a single bad chunk must not tear down the connection. Once submitted, the chain also has no flow control — you cannot pause mid-chain when the consumer falls behind. | Multishot ops (`RecvMulti`/`ReadMulti`) — one SQE yields an open-ended stream of completions, each returning a buffer id; the kernel preserves order; flow control is simply buffer availability (stop re-providing slots to pause). `IO_LINK` is retained only for genuinely bounded ordered sequences. | `arch.glm.md` |
| One streaming mechanism for every stream-like job | Conceptual economy and a single code path — one primitive covers byte ingestion (recv, file read) and ordered op sequences (write-then-fsync, open-then-stat) alike. | The two jobs have opposing requirements. Byte ingestion is indefinite and demand-driven; op sequences are bounded and want fail-the-rest atomicity. Forcing one mechanism onto both produces a muddle — chains lose flow control on streams; multishot loses atomicity on sequences. | Two mechanisms for two jobs — multishot for byte ingestion, windowed `IO_LINK` for ordered op sequences. Naming the distinction is what stopped the muddle. | `arch.glm.md`, `arch.gpt.md` (resolved by `arch.opus.md`) |
| Accepting the JS-boundary copy as the baseline, zero-copy deferred to a later phase | The current path (`consume_recv` copies pbuf bytes into a fresh `Vec`, then `Buffer::from`) is simple, obviously safe, and needs no external-memory/finalizer machinery; treating zero-copy as a phase-2 optimization keeps early phases low-risk. | The copy is the architectural ceiling, not a removable optimization — it caps throughput and latency regardless of how good the kernel path becomes. Deferring it entrenches a `Buffer`-construction path the whole runtime then depends on, so the later retrofit reaches every completion. | Zero-copy `BufferLease` is a day-one design constraint. The copy survives only as a pressure valve (copy-on-pressure), not as the baseline. | current code (`src/uring.rs`); `architecture.md`; `alloc.md` (Gap 3) |

### Buffers and recycle

| Alternative considered | Why it was tempting | Why we turn away | What we do instead | Origin |
|---|---|---|---|---|
| Pure zero-copy as the default (external Buffers over pbuf/fixed/ZCRX slots, recycle via finalizer, no copy fallback) | The cleanest expression of the north star — never copy, ever. External `Buffer`s backed directly by ring slots, recycle driven by the finalizer, no copy path. Maximally honest about "zero-copy from NIC/disk to JS," and removes the copy as a class of bug entirely. | V8 finalization is non-deterministic and, critically, *lagging* — it runs under memory pressure or heap growth, which means it fires *after* slot pressure has built, not before. A bounded buffer ring has a fixed slot count; any consumer that accumulates leases (a transform stream, a slow parser, a backlog) exhausts the ring, and the multishot op then stalls for lack of buffers — a deadlock that resolves only when GC eventually runs. This is the steady state under any consumer that does not release synchronously, not a rare edge case. Pure zero-copy makes liveness depend on GC timing and on every consumer being perfectly disciplined, which is not a dependable property. | Copy-on-pressure hybrid default — zero-copy while slots are healthy; when free slots cross a low-water mark, the worker copies that completion into a heap `Buffer` and recycles the slot immediately, trading the copy for liveness exactly when liveness is threatened. Pure zero-copy survives as a strict opt-in mode for disciplined pipelines. | `arch.glm.md` |
| Finalizer recycling ring slots directly | The simplest possible lifecycle — when V8 GCs the external `Buffer`, the finalizer returns the slot to the kernel (`recycle(bid)`) in the same breath. No back-channel, no executor handoff, no extra structure; ownership tracks GC exactly. | This is a correctness hazard, not an optimization gap. napi finalizers run on the **JS thread**. Under the modern ring flavors (`taskrun`, `zcrx`) the ring is `single_issuer`: only its owning executor thread may submit *any* SQE, including the re-provide. A JS-thread finalizer submitting to another thread's ring violates the single-issuer contract — the kernel rejects or corrupts the submission. So direct finalizer recycle is not merely slow, it is illegal under the chosen flavors. | The finalizer and `release()` hand the slot back to the owning executor via a dedicated structure (the recycle ring, next row), which is the only thread permitted to re-provide it. | `arch.glm.md` (hazard identified in `arch.opus.md`) |
| Routing recycle over the general command channel (eventfd + mpsc) | Reuse the existing JS→worker command path that already carries sends and closes. One fewer mechanism to design, build, and tune; the wakeup plumbing already exists and is proven. | Recycle is a categorically different traffic class from send/close commands. It is high-rate (every consumed buffer), fixed-size (a slot id), and allocation-free; send/close commands are lower-rate, variable-size control messages with their own batching and wake semantics. Multiplexing recycle onto the command channel puts command-channel wake/batch cost on the zero-copy hot path, and because recycle volume scales with throughput, that cost dominates under exactly the load where zero-copy matters most. It also couples two independent backpressure domains. | A dedicated per-ring lock-free MPSC recycle ring, written by JS-thread finalizers/`release()` and drained by the owning executor each tick. Allocation-free, sized to the buffer ring, and the natural home for the generation-guard check that makes stale-finalizer and double-release detection mechanical. | `arch.opus.md` (first instinct); `arch.glm2.md`, `arch.gpt2.md` |

> **Revisiting zero-copy.** The copy-on-pressure default is a liveness-driven compromise, not a verdict that zero-copy is unviable. Pure zero-copy becomes attractive — and the copy valve rarely fires — when consumers release synchronously (stream pipelines that process-then-release, fixed-size request/response), when the buffer ring is sized generously relative to in-flight leases, and when `RLIMIT_MEMLOCK` is raised to back a large slot count. The counters (`copiedBecausePressure`, `copiedBecauseBytes`, `leasedZeroCopyBytes`, `slotStarvationCount`) are the measurement surface: if `copiedBecausePressure` is near zero at target load, the strict-zero-copy policy is strictly better and should be selected per ring. The decision is operator-tunable and measurement-gated, not hard-coded — and worth re-evaluating once real workload traces exist.
>
> The send side is a separate, still-unresolved zero-copy surface. Today a JS `Buffer` is copied into a native `Vec` (often `Arc`'d, sometimes into a fixed-send slot) before submission, so the README's "zero-copy send" is really kernel page-pinning, not end-to-end zero-copy. That path is not addressed by `BufferLease` (which covers recv/read) and remains an open question of its own.

### Rings, executors, and topology

| Alternative considered | Why it was tempting | Why we turn away | What we do instead | Origin |
|---|---|---|---|---|
| Flavor and executor as independent axes ("N rings on M threads, freely") | Decouple ring count from thread count for maximum scheduling freedom — pick N rings for isolation, M threads for parallelism, compose arbitrarily. Clean abstraction, easy to reason about as two orthogonal knobs. | The kernel forbids it. `DEFER_TASKRUN` requires `SINGLE_ISSUER`, and single-issuer means exactly one thread may ever submit to or reap a given ring — it cannot migrate and two threads cannot share it. SQPOLL brings its own kernel poll thread, so "driving" an SQPOLL ring from a userspace thread is nearly a contradiction. "N rings on M threads freely" is unbuildable; the only legal composition is many-rings-per-thread, never one-ring-per-many-threads. | Executors place rings by compatible wait-discipline class (taskrun-enter, sqpoll-wake, blocking-timeout); one executor owns one thread and a set of rings whose flavors are compatible with that ownership. Isolation (dedicated vs shared executor) is an explicit per-tier knob trading thread count against failure blast radius. | `arch.glm.md` |
| A ring-count-blind core, with topology as a layer above it | Purity — the core "knows nothing about how many rings exist," so topology composes entirely above it as a separate layer. Clean layering, testable seams. | The runtime genuinely must own ring-count-aware resources — BGID allocation, `RLIMIT_MEMLOCK` accounting across pools, fixed-file tables, per-ring stats, executor placement. Pretending the core is ring-count-blind just pushes that knowledge into globals and hardcoded constants (the `BGID = 7` the codebase already suffers from). Separately, a topology *layer* is dishonest: topology concerns are not universal — a timer domain does not hand off fds, an fs domain does not route by source address. | A domain-blind (not ring-count-blind) runtime that owns ring-set resources directly; topology dissolved so routing/handoff policy lives in `domain/net` and cross-domain resource placement lives in `runtime`. | `architecture.md`; `arch.glm.md` |
| Treating ZCRX as a special case bolted beside the plain path | ZCRX has genuinely unique needs (CQE32, NIC queue registration, header/data split). Isolating it in its own code path keeps the common TCP path simple and unaffected. | ZCRX already ships the modern ring flavor (`single_issuer` + `defer_taskrun`) — it is the vanguard, not an outlier. Treating it as a special case hides the best-practice setup behind an "exception" and forces the driver to maintain two divergent paths (the plain blocking loop and the ZCRX path) that are converging anyway. | ZCRX is one flavor among five — the most aggressive one — and plain rings follow its lead. The driver is a flavor-keyed family, and "ZCRX is special" dissolves. | current code (`src/uring.rs`); `architecture.md` |
| The blocking driver + 1:1:1 (server/thread/ring) as the architecture | It is the shipping, benchmarked reality — one server, one worker thread, one ring, a blocking `submit_with_args` loop. Proven, no new concepts, no risk to the README numbers. | The blocking loop is one performance axis among several, and enshrining it as *the* driver forecloses the modern flavor ZCRX already proves. The 1:1:1 fusion forecloses priority tiers and lean topologies — four priority tiers would mean four idle threads each parked on its own 100 ms timeout, which is waste, not isolation. | A flavor-keyed driver family with `taskrun` as the default candidate (measured against `compat` as the kill-criterion gate); executors that decouple isolation (rings + budgets) from parallelism (threads). Blocking and 1:1:1 remain available as compat/isolated choices, not the architecture. | current code (`src/uring.rs`); `architecture.md` |

### Lifecycle and surface

| Alternative considered | Why it was tempting | Why we turn away | What we do instead | Origin |
|---|---|---|---|---|
| Deferring cancellation to a later phase | Ship the happy path first — accept, recv, send, stat, read — and add `AbortSignal`/`stream.destroy()`/timeout once the core is stable and the surface proven. Cancellation looks like a feature, not a foundation. | Retrofitting cancellation into a registry and handle layer that assumed one-shot completion is the canonical costly unwind. It reaches the registry (every entry must become addressable and cancellable), every handle shape (each needs an aborted terminal), and the stream lifecycle (multishot cancel must release outstanding slots). A registry not built cancellable from day one has to be torn apart to gain it. | Cancellation is first-class from the first line — a `request_id` is the cancel handle; `AsyncCancel` is submitted by id; the registry tracks cancel-requested to resolve the cancel/complete race; cancellation composes with the BufferLease generation guard so late finalizers no-op. | `architecture.md`; `arch.glm.md`; `arch.gpt.md` |
| A silent drop-in polyfill for `node:fs`/`node:net` (acceleratable subset only) | The boldest surface claim — `ferrings/fs` is a polyfill for `node:fs/promises`, API-identical, so consumers swap an import and get io_uring. Maximum reach, minimum friction. | A large slice of `node:fs` has no io_uring opcode — chmod, chown, utimes, readdir, realpath, readlink, listxattr. A "replacement" that silently cannot perform them is not a replacement, it is a correctness trap that fails at runtime on the first unsupported call. The same holds for TLS in `node:net`. A drop-in that covers only the acceleratable subset is dishonest by construction. | Transparent acceleration — the surface is API-identical, but each op takes an io_uring path where an opcode wins and a designed syscall/libuv fallback where none exists, with the accelerated-vs-fallback ratio visible to operators. The fallback list becomes a designed seam (`domain/fs/fallback.rs`), not an embarrassment. | `arch.glm.md`; opcode gaps in `fs.md` |
| Silent monkey-patching / a default loader hook as the integration | Zero-friction adoption — a loader hook or `--experimental-io-uring` flag wires ferrings behind `node:net`/`node:fs` automatically, so existing applications accelerate without code changes. | Silent process-global mutation is surprising, hard to debug, and impossible to reason about when something behaves differently. It directly contradicts the principle that fallback be *visible*. A bug caused by ferrings shadowing a builtin would be nearly unreproducible for the application owner. | Explicit `ferrings/*` modules first; an opt-in, loud loader hook for experimentation that announces what it shadows. Never silent monkey-patching of builtins. | `arch.glm.md` |
| The six-layer "tidy refactor" as the destination | A clean, low-risk reorganization of the two-file monolith into six well-separated layers — net, fs, core, topology, napi, caps. Improves the codebase without betting on anything new. | Too small for the machinery already present. It treats net and fs as the substrate's purpose rather than its first two tenants, leaves the JS-boundary copy and the 1:1:1 topology untouched, and does not name the runtime that is already trying to exist. It is a tidier monolith, not a destination worth the churn. | The runtime/planes model — a domain-blind runtime hosting pluggable domains, with the whole opcode space in scope, zero-copy as a day-one constraint, and executors decoupling isolation from parallelism. | `architecture.md` |

## Open Questions

These survive synthesis and require implementation and measurement.

- Does `taskrun` default match or beat the blocking driver on the existing TCP
  fast path? This is measured before making it the active default.
- Should mixed-flavor executors be forbidden or allowed with a reported dominant
  wait strategy?
- Does `ReadMulti` behave well with real filesystems, sparse files, network
  filesystems, and Node stream `highWaterMark` semantics?
- Does dedicated recycle-ring drain need to be fused with CQ drain under high
  lease churn?
- Can `worker_thread` backed execution respect single-issuer ownership while
  exposing useful transferable handles?
- Does priority routing need CPU scheduling policy (`nice`, `SCHED_BATCH`,
  cgroups) on top of ring, budget, and executor isolation?
- Which Node `fs` and `net` behaviors are in-scope for conformance before the
  optional loader hook is credible?

## Relationship To The Corpus

This document is the final synthesis to build from. It does not erase the design
history.

- [`architecture.md`](./architecture.md) remains the original tidy-refactor apex:
  valuable for the first Ring/Worker/Domain split and migration discipline, but
  too small for the runtime destination.
- [`arch.gpt.md`](./arch.gpt.md) is the closest v1 source for planes, Runtime,
  Completion Bus, BufferLease, iopoll, pressure policy, topology dissolution,
  and invariants.
- [`arch.opus.md`](./arch.opus.md) supplied the decisive mechanism corrections:
  `ReadMulti` for fs streams, finalizer thread affinity, copy-on-pressure,
  flavor/executor coupling, cancellation, observability, and kill criteria.
- [`arch.glm.md`](./arch.glm.md) supplied the strongest manifesto posture and the
  cleanest statement that ferrings should become the io_uring runtime for Node.
- [`arch.opus2.md`](./arch.opus2.md) supplies this document's narrative spine:
  two streaming jobs, BufferLease plus dedicated recycle ring, executor placement
  by wait discipline.
- [`arch.glm2.md`](./arch.glm2.md) supplies the concrete trait, flavor table,
  invariant set, source tree detail, pressure policy, and kill criteria breadth.
- [`arch.gpt2.md`](./arch.gpt2.md) supplies the central substrate framing,
  backpressure edges, fs operation detail, observability list, and code-grounded
  comparison.
- [`arch-review.glm2.md`](./arch-review.glm2.md) correctly identifies the final
  draft shape and resolves the recycle decision in favor of a dedicated ring.

The reference docs remain canonical background: [`multi-ring.md`](./multi-ring.md)
for ring topology and handoff facts, [`fs.md`](./fs.md) for filesystem opcode and
fallback mapping, [`alloc.md`](./alloc.md) for allocation pressure, and
[`structure.md`](./structure.md) for the older source map that should now be
revised against this final architecture.
