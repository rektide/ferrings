# arch.gpt2: cross-synthesis architecture

Status: advisory synthesis. Code, tests, measurements, and kernel behavior are
authoritative. This document compares and cross-synthesizes
[`arch.glm.md`](./arch.glm.md), [`arch.gpt.md`](./arch.gpt.md), and
[`arch.opus.md`](./arch.opus.md). It does not supersede the code, and it treats
all markdown in `.design/` as design input rather than law.

## Verdict

All three newer architecture drafts agree on the most important direction:
ferrings should become the **io_uring runtime for Node.js**, not merely a cleaner
TCP addon plus an fs addon. They also agree that the old six-layer refactor is
too small, that ZCRX is the vanguard of modern ring setup, that executors must
decouple isolation from thread count, that the JS copy boundary is structural,
and that net/fs are reference domains rather than the limit of ambition.

The best cross-synthesis is:

> ferrings is a domain-blind, ring-set-aware runtime. Its central mechanism is a
> **demand-driven streaming substrate**: multishot ring operations feed registered
> buffer slots, those slots become JS-visible buffer leases when safe, slot
> recycle returns through the ring owner, and copy-on-pressure keeps the system
> live. Domains plug into this runtime through op ranges, cancellable registries,
> dispatch tables, and transparent fallback arms. JS sees Promise, stream, and
> subscription handles over one completion bus. Operators see ring flavor,
> fallback, pressure, cancellation, handoff, and acceleration counters.

This accepts the GLM/GPT posture and runtime framing, but takes Opus's mechanism
corrections seriously: `ReadMulti` is the better fs stream primitive than linked
chains, finalizer-driven recycle cannot be allowed to bypass the single-issuer
ring owner, pure zero-copy needs copy-on-pressure to remain live, cancellation is
first-class, and every bold bet needs a kill criterion.

## Comparison

| Topic | `arch.glm.md` | `arch.gpt.md` | `arch.opus.md` | `arch.gpt2.md` decision |
|---|---|---|---|---|
| Overall posture | Strong manifesto: try the big thing first. | Runtime plane, resource ledger, completion bus, BufferLease. | More concrete and skeptical about hard mechanics. | Keep try-big posture, but require kill criteria and fallback counters. |
| Runtime vs library | io_uring runtime for Node. | Same, with explicit runtime/domain planes. | Same, with runtime domain-blind and domains topology-blind. | Runtime is domain-blind, ring-set-aware; domains are topology-blind. |
| Ring flavor | Modern flavor by default, ZCRX as vanguard. | Flavor axis with compat/taskrun/sqpoll/zcrx/iopoll. | Flavor and executor are coupled by single-issuer semantics. | Ring flavor is first-class; executor placement must respect flavor constraints. |
| Executor | N rings on M threads. | ExecutorSet with native or worker_thread-backed executors. | Executor sharing trades thread count against failure blast radius. | Executor is a placement and isolation knob, not just a thread pool. |
| Stream mechanism | Request ids plus `IO_LINK` ordering. | Bounded link windows, not unbounded chains. | `ReadMulti`/`RecvMulti` plus demand are better for streams. | Use multishot streams first; reserve linked chains for bounded compound ops. |
| Zero-copy JS | External ArrayBuffer over pbuf slots, hybrid release/finalizer. | BufferLease with pause/shed/copy/fail pressure policies. | Copy-on-pressure is required for liveness. | BufferLease is the interface; copy-on-pressure is part of the design, not a retreat. |
| Recycle path | Finalizer recycles slot. | Release/finalizer returns slot to runtime. | Finalizer must enqueue recycle to the ring owner. | Slot recycle is a command/source event owned by the single-issuer executor. |
| Cancellation | Mentioned mostly through `AsyncCancel` for routing. | Registry cleanup and cancellation in invariants. | Cancellation is first-class for Node semantics. | Every registry entry is cancellable from day one. |
| Drop-in Node surface | `node:net` / `node:fs` drop-in north star. | Explicit `ferrings/*` first, optional loader later. | Transparent acceleration with uniform fallback. | API-identical surfaces where possible; fallback invisible to caller, visible to operator. |
| Observability | Honest capabilities. | Capability matrix and fallback reports. | Observability is a product surface. | Observability is required runtime API, not only counters in `ServerInfo`. |
| Roadmap | Aggressive form first after structural work. | Vertical cuts around runtime, BufferLease, MsgRing, fs streams. | Substrate-first, then domains ride it. | Build the streaming substrate before fs breadth and before topology complexity. |

## Ground Truth From The Code

The shared design starts from facts visible in the current tree:

| Fact | Anchor | Consequence |
|---|---|---|
| The package is currently a NAPI layer plus a native monolith. | [`src/lib.rs`](../src/lib.rs), [`src/uring.rs`](../src/uring.rs) | The first work is extraction, but extraction should target a runtime, not a prettier monolith. |
| The running topology is one server, one worker thread, one ring. | [`start_server`](../src/uring.rs#L2327), [`start_tcp_server`](../src/uring.rs#L2607) | Ring, domain, worker, and thread are fused today. |
| Plain rings use `IoUring::new`; ZCRX uses `single_issuer` and `defer_taskrun`. | [`IoUring::new`](../src/uring.rs#L3029), [`build_zcrx_ring`](../src/uring.rs#L2153) | Modern flavor is already shipping in one path. Generalize it. |
| The blocking driver waits with `submit_with_args(1, 100ms)`. | [`wait_for_completions`](../src/uring.rs#L6171) | Driver behavior is a performance axis, not a helper detail. |
| `BGID = 7` and op tags are fixed constants. | [`BGID`](../src/uring.rs#L30), [`OP_ACCEPT..OP_COMMAND`](../src/uring.rs#L31) | Multi-ring and multi-domain require allocators. |
| `user_data` is already op plus token. | [`pack_user_data`](../src/uring.rs#L6191) | Request ids, connection ids, cancellation ids, and stream ids all fit the same triad. |
| Recv copies pbuf bytes to a heap `Vec` before JS sees them. | [`consume_recv`](../src/uring.rs#L1706), [`Buffer::from`](../src/uring.rs#L4876) | Zero-copy must be designed at the JS boundary, not just in kernel op selection. |
| JS sends copy into native-owned bytes before ring submission. | [`send`](../src/lib.rs#L451), [`queue_tcp_send`](../src/uring.rs#L5072) | Send-side zero-copy claims must distinguish kernel page-pinning wins from JS/native copies. |
| JS commands already use mpsc plus eventfd. | [`enqueue_command`](../src/lib.rs#L304), [`drain_tcp_commands`](../src/uring.rs#L4040) | The command source can carry sends, cancels, handoff fallback, and buffer recycle. |
| `ReadMulti` exists in `io-uring` 0.7.12. | `opcode::ReadMulti` in local crate source | File streams should attempt multishot read before linked read chains. |

## The Synthesis Model

### Runtime

`runtime/` is process-scoped and ring-set-aware. It owns resources and lifecycle,
but no domain-specific behavior.

Runtime responsibilities:

- Ring ids, ring flavor, queue geometry, and ring lifecycle.
- Executor placement, including failure-isolation policy.
- BGID allocation, memlock accounting, fixed-buffer pools, pbuf rings, ZCRX areas,
  and fixed-file table policy.
- Op-tag range allocation and request id generation.
- Completion bus, command sources, cancellation routing, and shutdown drain.
- Capability matrix: kernel support, requested flavor, active flavor, active
  opcode path, downgrade reason.
- Observability: runtime, executor, ring, domain, op, fallback, pressure, and
  cancellation metrics.

The runtime is not ring-count-blind. It cannot be. BGIDs, memlock, executor
placement, fixed files, and stats all exist because rings are plural. The real
purity line is domain-blindness: `runtime/` should compile and test with a noop
domain and no `net` or `fs` code present.

### Executor

`executor/` maps rings onto execution contexts. It is where the architecture
admits a real tradeoff:

| Isolation mode | Meaning | Use |
|---|---|---|
| `thread` | One executor thread owns one ring or one critical ring set. | Admin/control plane, ZCRX, tiers that need failure isolation. |
| `shared` | One executor owns several compatible rings. | Mostly idle tiers, bulk groups, domain isolation where resource isolation is enough. |

Ring flavor and executor placement are coupled:

- `single_issuer` and `defer_taskrun` mean one userspace issuer owns the ring.
- One executor can own many single-issuer rings, but a single ring must not
  migrate across arbitrary threads.
- SQPOLL spends a kernel poll thread, so it reduces userspace wake cost but is
  not free for every tier.
- ZCRX remains likely to need dedicated placement because of CQE32 and NIC queue
  binding.
- `attach_wq` can become a runtime policy for sharing kernel async workers across
  rings.

This is more precise than simply saying "N rings on M threads." The actual rule
is: N rings on M **compatible ring owners**, with failure blast radius chosen by
configuration and reported in diagnostics.

### Ring Flavor

Ring flavor is a requested and active state, not a boolean option.

| Flavor | Setup | Role | Fallback |
|---|---|---|---|
| `taskrun` | `single_issuer` + `defer_taskrun`, plus optional `coop_taskrun`, `taskrun_flag`, `no_sqarray` | Default candidate. | `compat` on unsupported kernels or benchmark regression. |
| `sqpoll` | `setup_sqpoll(idle)`, optional CPU affinity | Latency tiers or high-frequency small I/O. | `taskrun` or `compat`. |
| `zcrx` | taskrun base + CQE32 + ZCRX registration | NIC zero-copy receive. | provided-buffer recv. |
| `iopoll` | `setup_iopoll` for direct-I/O files | Specialized storage workloads. | taskrun/compat fs ring. |
| `compat` | `IoUring::new` | Broadest fallback and baseline. | none. |

Every ring reports `flavorRequested`, `flavorActive`, setup flags, probe results,
and downgrade reason.

### Domain

Domains are topology-blind. A domain describes behavior; the runtime maps it to
rings and executors.

Domain responsibilities:

- Claim an op-tag range.
- Maintain a cancellable registry keyed by request id, connection id, slot id, or
  another token type.
- Build SQEs for its operations.
- Dispatch CQEs by op tag and token.
- Expose command sources to the runtime.
- Emit completions onto the runtime completion bus.
- Define fallback behavior for operations without an io_uring path.
- Provide per-domain stats and diagnostic labels.

`net` and `fs` are in-tree reference domains. Timers, poll/watch, process wait,
sync/futex, device commands, and copy/splice are future domains on the same
contract. Third-party domains should be possible once the trait is stable enough.

## The Central Substrate

The central substrate combines four ideas that the earlier drafts split apart:
streaming, zero-copy, command sources, and backpressure.

### Ingestion

The first-choice streaming ingestion is multishot:

- Net recv uses `RecvMulti` or `RecvMultiBundle`, as today.
- Fs read streams should attempt `ReadMulti` because the crate exposes
  `IORING_OP_READ_MULTISHOT` with buffer selection.
- Bounded linked SQE chains remain useful for compound one-shot operations, not
  as the primary stream engine.
- Sequential demand-driven reads remain the fallback when `ReadMulti` is absent,
  misbehaves for a filesystem, or interacts poorly with `highWaterMark`.

This chooses Opus over GLM/GPT on the biggest mechanism dispute. Streams want
demand and indefinite length. Linked chains are fixed-length and fail as a unit;
they are a tool, not the stream substrate.

### BufferLease

`BufferLease` is the JS-visible zero-copy contract. It can be backed by a pbuf
slot, fixed-buffer slot, ZCRX packet area, or heap copy. The interface is stable
even when the backing mode changes.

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
  release()
}
```

Release rules:

- Cooperative JS calls `release()` or stream machinery releases after consumption.
- Finalizers are a safety net, not the hot path.
- Finalizers and release calls enqueue recycle work to the ring owner. They do
  not mutate ring state directly.
- Generation ids prevent stale finalizers and double release.
- Recycle batching is required because the command source becomes part of the
  data path.

### Copy-On-Pressure

Pure zero-copy is not robust enough as the default behavior. JS can hold buffers
longer than the ring can tolerate. The runtime therefore needs pressure states:

| State | Behavior |
|---|---|
| healthy | Deliver zero-copy leases. |
| low free slots | Prefer cooperative backpressure: pause stream pull, stop re-arming where possible. |
| critical free slots | Copy current completion into heap memory, recycle slot immediately, count `copyOnPressure`. |
| exhausted | Apply edge policy: pause, shed, fail, or close depending on domain/tier. |

Copy-on-pressure is not surrender. It is the mechanism that lets zero-copy be the
normal path without making liveness depend on V8 GC timing or perfect users.

### Command Source

The command source is no longer just JS send/close. It is the ring-owner ingress
for:

- JS sends and closes.
- Buffer lease release and finalizer recycle.
- `AbortSignal`, `destroy()`, and timeout cancellation.
- Handoff fallback when `MsgRingSendFd` is unavailable.
- Runtime diagnostics commands.

This makes command capacity, batching, and wake strategy part of the runtime
hot-path design. If eventfd+mpsc is too slow for recycle, the fallback is not to
abandon BufferLease. The fallback is a lighter recycle queue drained by the same
single-issuer executor.

### Backpressure

Every bounded edge gets one explicit policy vocabulary:

| Edge | Examples | Policies |
|---|---|---|
| Ring slots | pbuf, fixed read buffers, ZCRX packets | pause, copy-on-pressure, shed/fail |
| SQ/CQ depth | too many in-flight ops | pause source, batch, reject |
| Command source | sends, cancels, recycles | pause producer, count drop only for droppable commands |
| Handoff | listener to pool | pause accept, shed fd with close, degrade tier |
| JS completion queue | TSFN or future bus | batch, pause native source, shed diagnostics |
| Stream demand | `highWaterMark`, async iterator pull | pause read/recv, resume on demand |

Silent drops are bugs except for explicitly droppable diagnostics. A full handoff
queue is never a harmless drop because it can leak or double-own an fd.

## Completion Bus And JS Handles

Every logical operation has a request id. The registry owns its native state. JS
handles observe completions for that id.

| Handle | Native shape | JS shape | Terminal condition |
|---|---|---|---|
| one-shot | one SQE or bounded compound op | `Promise` | first completion or cancellation |
| finite stream | multishot or demand window | `Readable`, `Writable`, async iterator | EOF, close, destroy, abort, or error |
| infinite stream | multishot until close | `EventEmitter`, `Readable`, subscription | close, abort, or destroy |
| diagnostics | runtime control stream | observer/subscription | unsubscribe |

Cancellation is part of the bus:

- `AbortSignal`, `stream.destroy()`, connection close, and request timeout all map
  to `cancel(request_id)`.
- The registry tracks cancel-requested, completed, and cancel-completed states to
  handle races.
- `AsyncCancel` is the io_uring mechanism when an SQE is in flight.
- Multishot cancellation terminates the stream and releases all outstanding slot
  ownership through the same cleanup path.
- Cancellation completions are observable in counters and handle terminal states.

This is the strongest fusion of all three designs: GPT/GLM's completion bus,
Opus's demand/recycle/cancellation corrections, and the existing op-token scheme.

## Net Domain

The net domain should preserve the current TCP fast path while becoming a runtime
domain.

Net domain target:

- The single-ring path remains the benchmark-preserving baseline.
- Accept and recv are stream sources over the central substrate.
- Existing event-style `TcpEvent` stays as compatibility JS, but native internals
  use typed completions and numeric discriminators.
- Listener/pool split becomes a topology option, not a mandatory cost for simple
  servers.
- Handoff attempts `MsgRingSendFd` and fixed-file tables first; mpsc+eventfd is
  the fallback behind the same ownership API.
- Routing starts with listener-bound and source-address rules. Peek routing needs
  cancellation machinery first.
- Tier policy exposes isolation mode, flavor, buffer budget, handoff policy, and
  fallback behavior.

fd ownership invariants are non-negotiable: one closing owner, one transfer
boundary, no listener close after handoff, no target use before receipt.

## Fs Domain

The fs domain should not start as a bag of one-shot promises. It should prove the
central substrate.

Fs domain target:

- One-shot metadata: `Statx`, `OpenAt`/`OpenAt2`, `Close`, `UnlinkAt`,
  `RenameAt`, `MkDirAt`, `LinkAt`, `SymlinkAt`, `Fsync`, `Ftruncate`, xattr
  get/set where available.
- Streams: `ReadMulti` with buffer selection first, then sequential reads or
  `ReadFixed` windows as fallback. Writes use `Write`/`WriteFixed` with JS stream
  backpressure.
- Copy paths: `Splice` where possible.
- Fallback ops: chmod/chown/utimes/readdir/realpath/readlink/listxattr and other
  no-opcode cases.
- File handles: fd and optional fixed-file-slot ownership in the fs registry.
- Node surface: `ferrings/fs/promises` and `ferrings/fs` aim for API identity,
  not merely similar signatures.

The first fs proof should include a stream. `stat` proves request correlation;
`createReadStream` proves the actual runtime.

## Transparent Acceleration

"Drop-in" cannot mean "only the operations io_uring accelerates." Node's fs and
net surfaces include operations without direct io_uring wins. The right product
model is transparent acceleration:

- Caller gets Node-compatible behavior where ferrings claims compatibility.
- Runtime chooses accelerated io_uring path when available and beneficial.
- Runtime falls back to syscall/libuv-style behavior when no opcode or no safe
  fast path exists.
- Fallback is invisible to the caller but visible to the operator.

This turns fallback from a shameful exception into a designed domain arm. The
operator-facing API must report accelerated vs fallback ratio per operation.

## Observability As Runtime API

`ServerInfo` is not enough for a runtime. The runtime should expose structured
diagnostics:

- Per runtime, executor, ring, domain, op, and JS handle counters.
- Ring flavor requested vs active, setup flags, downgrade reasons.
- Memlock budget, BGID allocation, fixed-file table usage.
- Buffer slot pressure, lease lifetimes, recycle latency, finalizer recycle count,
  copy-on-pressure count.
- Command source depth, recycle queue depth, TSFN/completion queue depth.
- Cancellation requested, cancellation won, completion won race, cancel failures.
- Handoff attempted, handoff mode, handoff latency, rejected/shed handoffs.
- Accelerated vs fallback per operation.

Without this, transparent fallback and copy-on-pressure become silent behavior
changes. With it, they become controllable runtime policy.

## Source Shape

This is the synthesized target tree. It keeps GPT's planes, GLM's layer honesty,
and Opus's central substrate.

```text
src/
  lib.rs

  napi/
    mod.rs
    runtime.rs          // RuntimeHandle, diagnostics, topology config
    net.rs              // Node-shaped net surface and compatibility events
    fs.rs               // fs/promises, fs streams, FileHandle
    handles.rs          // Promise, stream, subscription handle glue
    buffer.rs           // BufferLease, release/finalizer bridge
    options.rs
    info.rs

  runtime/
    mod.rs
    ring.rs             // RingId, RingCtx, queue geometry
    flavor.rs           // taskrun, sqpoll, zcrx, iopoll, compat
    executor.rs         // placement, compatible ring ownership, isolation knob
    driver.rs           // flavor-derived driver family
    op.rs               // op ranges, user_data, request ids
    registry.rs         // common cancellable registry contracts
    stream.rs           // multishot ingestion, demand, BufferLease production
    buffers.rs          // pbuf, fixed buffers, ZCRX packet leases
    command.rs          // sends, recycles, cancels, control commands
    cancel.rs           // AsyncCancel and cancel/complete race handling
    budget.rs           // BGID, memlock, fixed files
    completion.rs       // native completion bus and batching
    observe.rs          // metrics and diagnostics snapshots
    caps.rs             // kernel and active-path capability matrix

  domain/
    mod.rs              // Domain trait: op range, registry, dispatch, fallback
    net/
      mod.rs
      listener.rs
      pool.rs
      connection.rs
      handoff.rs
      routing.rs
      backpressure.rs
    fs/
      mod.rs
      request.rs
      stream.rs
      builders.rs
      fallback.rs
      stat.rs
    timer/
    poll/
    process/
    sync/
```

`topology/` does not need to be a separate layer. Runtime owns placement,
budgets, and ring relations. Net owns socket-specific routing and handoff
semantics. Domains do not reference each other.

## Roadmap

Structural work may stage safely. Feature work should attempt the destination
form first, with explicit fallback criteria.

1. **Alloc and constants in place.** Reuse completion drain buffers, replace
   string event discriminators internally, introduce BGID allocation, and add
   memlock accounting while still in the current monolith.
2. **Extract runtime spine by code motion.** Move op packing, ring setup,
   buffers, stats, errors, command wake, probes, and ZCRX support into runtime
   modules without changing behavior.
3. **Add flavor axis and executor.** Make `taskrun` the default candidate ring
   flavor, keep `compat` as measurable fallback, and introduce executor
   placement with isolation mode.
4. **Build the streaming substrate.** Implement BufferLease, multishot ingestion,
   recycle commands, copy-on-pressure, demand backpressure, and related
   observability. Retrofit net recv onto it before adding fs breadth.
5. **Make cancellation and the Domain trait real.** Add cancellable registries and
   convert net into the first domain. Keep the public TCP API compatible.
6. **Add fs as a stream-capable domain.** Implement a narrow but meaningful set:
   stat/open/read stream/write/close/unlink, with transparent fallback and
   accelerated-vs-fallback reporting.
7. **Add multi-ring topology.** Attempt `MsgRingSendFd` handoff first, with fixed
   files where useful, and expose listener/pool tiers with explicit isolation,
   flavor, and backpressure policy.
8. **Expand Node surfaces and future domains.** Add conformance tests against
   Node behavior, then timers, poll/watch, process, sync, and copy domains as the
   extension point matures.

## Bold Bets And Kill Criteria

| Bet | First attempt | Fallback | Kill criterion |
|---|---|---|---|
| Modern ring default | `single_issuer` + `defer_taskrun` for normal rings | `compat` | Kernel rejects it or README benchmark path regresses materially. |
| SQPOLL tier | Admin/high tier SQPOLL with explicit CPU budget | taskrun/compat | Latency win does not justify kernel-thread cost. |
| Multishot fs streams | `ReadMulti` + buffer selection | sequential demand reads or `ReadFixed` windows | Unsupported, over-reads beyond demand, or performs worse than fallback. |
| BufferLease zero-copy | external Buffer over ring slot | copy-backed lease | Copy-on-pressure dominates at target load, or recycle path bottlenecks. |
| Recycle through command source | batched recycle commands to ring owner | lighter lock-free recycle queue drained by executor | eventfd/mpsc wake cost appears in hot path. |
| `MsgRingSendFd` handoff | direct kernel handoff with fixed-file support | mpsc+eventfd handoff | Not available or not cheaper enough than fallback. |
| Shared executor tiers | multiple compatible rings per executor | thread isolation per critical tier | Failure blast radius or scheduling contention is unacceptable. |
| Transparent fallback | API-compatible fallback per op | explicit unsupported operation | Semantics cannot match Node closely enough. |

## Invariants

- Runtime is domain-blind and ring-set-aware.
- Domains are topology-blind and do not reference each other.
- Ring flavor and active fallback state are observable.
- A ring owns its registered buffers, pbuf rings, ZCRX packets, and fixed-file
  slots.
- Buffer slots are either leased to JS or available to the kernel, never both.
- Buffer recycle returns through the owning executor or a queue it drains.
- Every registry entry has completion, cancellation, shutdown, and abandonment
  cleanup paths.
- Every bounded edge has an explicit backpressure policy.
- Fallback is invisible to callers and visible to operators.
- The single-ring TCP fast path remains benchmark-protected.
- Multi-ring fd handoff has one ownership boundary and one closing owner.

## Relationship To The Three Drafts

`arch.glm.md` is the strongest manifesto. It names the north stars and correctly
rejects the timid refactor. Its weak point is treating linked chains and direct
finalizer recycle too optimistically.

`arch.gpt.md` is the clearest runtime shape. It names Runtime, ExecutorSet,
RingSet, CompletionBus, BufferLease, and fallback policy. Its weak point is that
the central substrate is spread across sections instead of made the spine.

`arch.opus.md` is the strongest mechanism audit. It corrects streaming toward
`ReadMulti`, forces recycle through the ring owner, adds copy-on-pressure,
cancellation, observability, and kill criteria. Its weak point is that it can
understate the value of the GPT/GLM plane model and public Node surface framing.

This synthesis keeps the destination from GLM, the runtime planes from GPT, and
the mechanism discipline from Opus. The resulting architecture is bolder than
the original `architecture.md`, but less hand-wavy than a pure manifesto: it
states exactly which aggressive mechanisms to try first and how to know when to
fall back.
