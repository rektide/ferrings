# arch.gpt: ferrings as the Node io_uring runtime

Status: advisory candidate architecture. The code, tests, measurements, and
kernel behavior are authoritative. The existing `.design/*.md` files are useful
context, not law; this document is intentionally a bolder competing synthesis of
the same facts.

## Thesis

ferrings should not become "the TCP addon that also grew an fs addon." That is
too small for the machinery already present. ferrings should become the
**io_uring runtime for Node.js**: a multi-ring, multi-domain substrate that can
host Node-compatible networking, filesystem, timers, polling, process, and sync
I/O surfaces while preserving per-ring isolation and honest capability reports.

The current code already contains the embryo of that runtime:

- A NAPI layer in [`src/lib.rs`](../src/lib.rs) exposes options, classes,
  thread-safe callbacks, and the JS-to-native command path.
- A single native engine in [`src/uring.rs`](../src/uring.rs) owns ring setup,
  probes, pbuf rings, registered send buffers, ZCRX, socket state, worker loops,
  op tagging, SQE builders, stats, and shutdown.
- The existing user surface in [`index.js`](../index.js) and
  [`tcp-transport.js`](../tcp-transport.js) already proves that a native
  io_uring worker can sit behind a familiar Node-style API.

The mistake would be to tidy that embryo into only cleaner `net/` and `fs/`
modules. The right move is to name the runtime that is trying to exist, then let
net and fs become the first domains hosted by it.

## Current Reality To Respect

This proposal is grounded in the current implementation, not in a desired tree.

| Current fact | Code anchor | Architectural meaning |
|---|---|---|
| One server creates one native worker thread and one ring | [`start_server`](../src/uring.rs#L2327), [`start_tcp_echo_server`](../src/uring.rs#L2467), [`start_tcp_server`](../src/uring.rs#L2607) | Ring, worker, thread, and domain are fused today. |
| Plain rings use `IoUring::new`; only ZCRX uses modern setup flags | [`IoUring::new`](../src/uring.rs#L3029), [`build_zcrx_ring`](../src/uring.rs#L2153) | ZCRX is not an exception to hide. It is the modern-ring vanguard. |
| The loop blocks through `submit_with_args` with a 100 ms timeout | [`wait_for_completions`](../src/uring.rs#L6171) | Driver flavor is a first-class performance decision, not a helper function. |
| `BGID` and op tags are hardcoded constants | [`BGID`](../src/uring.rs#L30), [`OP_ACCEPT..OP_COMMAND`](../src/uring.rs#L31) | Any second ring or domain needs a runtime allocator, not more constants. |
| `user_data` is `(op << 56) | token` | [`pack_user_data`](../src/uring.rs#L6191), [`pack_connection_user_data`](../src/uring.rs#L6195) | The op/token/registry triad is the correct universal correlation model. |
| Recv copies pbuf bytes into a fresh `Vec` before making a JS `Buffer` | [`consume_recv`](../src/uring.rs#L1706), [`Buffer::from`](../src/uring.rs#L4876) | The JS boundary is the real ceiling, not a later optimization. |
| JS send copies `Buffer` into a `Vec`, often then into `Arc<[u8]>`, sometimes then into a fixed slot | [`send`](../src/lib.rs#L451), [`queue_tcp_send`](../src/uring.rs#L5072), [`FixedSendBufferPool::alloc`](../src/uring.rs#L1421) | "Zero-copy send" currently means less kernel page pinning, not zero JS/native copying. |
| The TCP event sink is a TSFN plus `TcpEvent` strings | [`TcpEvent`](../src/lib.rs#L188), [`TcpEventEmitter`](../src/uring.rs#L1297), [`event_type`](../src/uring.rs#L4877) | The native-to-JS edge needs a typed completion bus, not ad hoc event structs. |
| JS commands are a bounded mpsc queue plus eventfd wake | [`enqueue_command`](../src/lib.rs#L304), [`submit_command_read`](../src/uring.rs#L5196), [`drain_tcp_commands`](../src/uring.rs#L4040) | This is a reusable work source, but a full queue is a policy decision, not a drop. |
| The io-uring crate already exposes the relevant future primitives | `io-uring` 0.7.12 | `setup_sqpoll`, `setup_defer_taskrun`, `setup_single_issuer`, `MsgRingSendFd`, `ReadFixed`, `WriteFixed`, `FixedFdInstall`, `Timeout`, `PollAdd`, `EpollCtl`, `Futex*`, and `WaitId` are in reach. |

These facts point to a runtime. They do not point to another specialized server
class.

## North Stars

Everything in the architecture must serve these goals. If a layer split is clean
but blocks one of these, the layer split is wrong.

1. **Node-compatible surfaces, not novelty APIs.** The destination is an
   io_uring backend for Node-shaped `net`, `fs/promises`, `fs` streams, timers,
   watches, and process I/O. The package can expose explicit `ferrings/*`
   entrypoints first, but the design target is drop-in behavior verified against
   Node conformance tests.
2. **Modern ring flavor by default.** `single_issuer` + `defer_taskrun`, and
   where useful `coop_taskrun`, `taskrun_flag`, `no_sqarray`, and `SQPOLL`, are
   not exotic tuning flags. They are ring flavors the runtime selects and probes.
   Plain blocking rings are the compatibility flavor.
3. **N rings on M executors.** Isolation comes from separate rings, budgets,
   registries, and ownership rules. Parallelism comes from executors. The current
   1 ring = 1 thread model is one deployment shape, not the architecture.
4. **Zero-copy to JS `Buffer` as a design constraint.** pbuf, fixed-buffer, and
   ZCRX memory must be representable as JS-visible leases whose lifetime is tied
   to explicit release and finalization. Copying is an explicit fallback policy
   with counters, not the baseline shape.
5. **One completion stream mechanism.** Promises, finite streams, infinite
   streams, and events are all JS handle shapes over one request-id-correlated
   native completion stream.
6. **The whole opcode space is in scope.** `net` and `fs` are reference domains.
   Timers, poll/epoll bridges, inotify watches, futex sync, process waits, splice,
   and device commands are future domains on the same runtime.
7. **Honest capabilities and fallbacks.** Every downgrade is visible before or
   during use: plain ring instead of modern ring, copy instead of slot lease,
   raw fd instead of fixed fd, syscall fallback instead of an io_uring opcode,
   mpsc handoff instead of `MsgRingSendFd`.
8. **The current TCP fast path remains sacred.** A single default TCP server must
   not pay for fs, plugins, topology, or streams it does not use.

## Destination In One Picture

The runtime has planes, not just layers. Domains plug sideways into the runtime;
Node surfaces sit above it.

```text
JS surface plane
  ferrings/net        ferrings/fs/promises      ferrings/fs streams
  ferrings/runtime    ferrings/diagnostics      optional drop-in loader

NAPI handle plane
  RuntimeHandle       DomainHandle              CompletionHandle
  BufferLease         StatsSnapshot             CapabilityReport

Runtime plane
  Runtime
    ResourceLedger: BGIDs, memlock, pbuf slots, fixed buffers, fixed files
    ExecutorSet: N rings on M native threads or worker_thread-backed executors
    RingSet: ring ids, ring flavor, queue geometry, lifecycle, health
    CompletionBus: request-id-correlated, ordered native-to-JS delivery
    CapabilityMatrix: kernel, ring flavor, opcode, domain, fallback state

Domain plane
  net       fs       timer       poll/watch       sync       process       device
  each domain = sources + registry + op-tag range + SQE builders + dispatch

Kernel plane
  io_uring 0.7.x + libc + Linux kernel + NIC/storage/device capabilities
```

`core` should therefore be renamed conceptually to `runtime`. The word `core`
encourages purity games like "core knows nothing about ring count." The runtime
absolutely knows about ring count because BGIDs, memlock, fixed-file tables,
stats, and executor placement only exist because more than one ring can exist.
The load-bearing purity invariant is narrower and stronger:

> The runtime is **domain-blind**. It owns rings, resources, completion routing,
> and executors. It does not know whether a domain is TCP, fs, timers, or futex.

## The Five Axes

The current code collapses five axes into one worker body. The destination keeps
them independent.

### 1. Runtime

`Runtime` is the process-scoped owner of resources and lifecycle. It replaces
implicit globals and hardcoded constants with explicit ledgers.

Runtime responsibilities:

- Allocate buffer group ids instead of using [`BGID = 7`](../src/uring.rs#L30).
- Account `RLIMIT_MEMLOCK` across pbuf rings, registered buffers, ZCRX regions,
  and future fs fixed-buffer pools.
- Allocate op-tag ranges so domains do not collide in the top byte of
  `user_data`.
- Own fixed-file table policy: disabled, table-per-ring, or handoff-installed.
- Aggregate stats by runtime, executor, ring, domain, and JS surface.
- Cache and expose capability probes. A capability is not just "kernel supports
  opcode"; it is "this ring/domain currently uses or downgraded this path."
- Own graceful shutdown ordering: stop sources, cancel or drain in-flight work,
  settle JS handles, release slots, unregister buffers/files, close fds once.

### 2. Executor

`Executor` drives one or more rings. It is the missing concept between "worker"
and "ring."

Executor responsibilities:

- Maintain the drive strategy for its assigned rings: blocking wait,
  taskrun/defer-taskrun enter, SQPOLL wake, or ZCRX CQE32 drain.
- Preserve single-issuer rules. A single-issuer ring can be driven by one
  executor task; multiple rings can share that task.
- Provide placement policy: dedicated native thread, shared native thread,
  pinned CPU, nice/cgroup hints, or a Node `worker_thread` backed proxy.
- Report starvation and idle cost. A four-tier topology should not imply four
  idle threads unless that is the chosen executor policy.
- Isolate failures by ring and domain registry even when an executor thread hosts
  multiple idle rings.

The first executor can still be "one native thread per ring" because that is how
the current code works. It should not be the type system's answer to all future
topologies.

### 3. Ring

`Ring` is the kernel object plus registered resources. It is not a domain and
not a thread.

Ring configuration is a flavor plus geometry:

| Flavor | Setup | Default role |
|---|---|---|
| `compat` | `IoUring::new` | Fallback when modern flags fail or are disabled. |
| `taskrun` | `single_issuer` + `defer_taskrun`, optionally `coop_taskrun` / `taskrun_flag` / `no_sqarray` when supported | Candidate default for most rings. ZCRX already proves part of this path. |
| `sqpoll` | `setup_sqpoll(idle)` with capability and CPU-budget checks | Latency or high-IO tiers that can spend a kernel poll thread. |
| `zcrx` | `single_issuer` + `defer_taskrun` + CQE32 + NIC queue registration | Hardware-bound receive rings. |
| `iopoll` | `setup_iopoll` for direct-I/O capable files only | Future fs/storage specialization, not a general fs default. |

The architecture should attempt `taskrun` as the normal ring flavor and SQPOLL
where the tier says it can burn CPU. Fallback to `compat` is allowed only through
the same `RingFlavor` interface and must be reported.

### 4. Domain

`Domain` owns behavior: work sources, registries, SQE builders, dispatch, and
JS-facing completion semantics. It receives ring services from the runtime.

Pseudo-trait shape:

```rust
trait Domain {
    const NAME: &'static str;

    fn tag_range(&self) -> OpRange;
    fn arm_sources(&mut self, ring: &mut RingCtx) -> Result<()>;
    fn drain_commands(&mut self, ring: &mut RingCtx) -> Result<()>;
    fn dispatch(&mut self, ring: &mut RingCtx, cqe: Completion) -> Result<()>;
    fn maintain(&mut self, ring: &mut RingCtx) -> Result<()>;
    fn shutdown(&mut self, ring: &mut RingCtx, mode: ShutdownMode) -> Result<()>;
}
```

`net` and `fs` are not special in the runtime. They are the first two domain
implementations.

### 5. JS Handle

The JS handle is not the native domain. It is the way JavaScript observes a
native request id.

| Native completion stream | JS handle | Examples |
|---|---|---|
| One completion, terminal | `Promise<T>` | `stat`, `open`, `unlink`, `close`, `fsync` |
| Ordered finite completions, terminal | `Readable`, `Writable`, async iterator | `createReadStream`, `createWriteStream`, finite file reads |
| Ordered unbounded completions until cancel/close | `EventEmitter`, `Readable`, subscription | TCP recv, inotify watch, poll bridge |
| Control stream | diagnostics handle | stats, health, capability changes |

This split prevents the runtime from caring whether JS wants a Promise or a
stream. The runtime emits completions. JS handles interpret them.

## Completion Bus: The Unifying Primitive

The existing docs split sinks into "fire-and-forget events" and "Promise
settlement." That is too small. The actual primitive should be a
request-id-correlated completion bus.

Every submitted SQE carries:

- An op tag allocated from the domain's range.
- A token, usually a request id, connection id, or slot id.
- Optional sequence and link metadata stored in the domain registry when the 56
  token bits are not enough.

Every CQE becomes:

```text
Completion {
  runtime_id,
  ring_id,
  domain_id,
  request_id,
  sequence,
  op,
  result,
  flags,
  payload
}
```

The JS side keeps handle maps keyed by `request_id`. A one-shot Promise deletes
the handle on the first terminal completion. A file read stream keeps the handle
until EOF or cancel. A TCP connection keeps the handle until close. This is the
same mechanism, not three mechanisms.

`IOSQE_IO_LINK` is useful but not magical. It should be used for bounded chains
where the kernel's in-order and fail-the-rest semantics match the requested
operation. Streams should submit chain windows, not one unbounded chain, so JS
backpressure and slot pressure can stop the next window.

## Buffer Leases: The Zero-Copy Contract

The current receive path recycles pbuf slots immediately after copying bytes into
a `Vec` and then into a JS `Buffer` wrapper. That is safe, but it caps the design.
The runtime needs a different contract: **BufferLease**.

A `BufferLease` is a JS-visible handle to bytes owned by a ring resource:

```text
BufferLease {
  ring_id,
  pool_id,
  slot_id,
  generation,
  len,
  buffer,
  release()
}
```

The `buffer` is backed directly by a pbuf slot, fixed-buffer slot, or ZCRX packet
area when the runtime can make that safe. The slot returns to the runtime when JS
calls `release()` or when the finalizer runs. Cooperative release is the fast
path; finalization is the safety net.

This creates a real pressure problem: JS can hold too many buffers and starve a
bounded ring. The answer is not to avoid zero-copy. The answer is explicit slot
pressure policy:

| Pressure policy | Behavior | Where it fits |
|---|---|---|
| `pause` | Stop arming more recv/read SQEs until leases return | Admin/high priority, streams with backpressure |
| `shed` | Close or reject with a counter | Bulk traffic or lossy domains |
| `copy-on-pressure` | Copy only when slot pressure crosses a threshold | Compatibility mode, must be counted |
| `fail` | Reject the operation immediately | Strict zero-copy modes and diagnostics |

This turns today's hidden copy into a chosen policy. Counters such as
`recvCopyBytes` already exist; the runtime should expand them to distinguish
`copiedBecauseCompat`, `copiedBecausePressure`, and `leasedZeroCopyBytes`.

## Net Domain

The net domain should be split into listener, pool, and connection state, but the
bolder target is not just a tidier TCP module. The target is a Node-compatible
network backend with explicit topology.

Net domain responsibilities:

- Listener sources: `accept_multi`, optional `Socket`-created listeners later,
  and static listener-bound routing.
- Pool sources: handoff completions, JS send/close commands, and optional direct
  accepts for independent servers.
- Connection registry: fd, connection id, optional fixed fd, tier, receive
  lease state, send queue, active send, close state.
- Handoff: attempt `MsgRingSendFd` first, not mpsc first. The mpsc+eventfd path
  can remain the compatibility implementation behind the same ownership API.
- Fixed files: attempt fixed fd tables for pool rings where handoff is active.
  Raw fd mode is the fallback, with counters.
- Streams: expose TCP receive as the infinite-stream handle shape over the
  completion bus. The current `TcpEvent` facade can remain as compatibility JS.
- Routing: start with listener-bound and source-address rules, but keep the
  type shape open for peek-then-handoff plus `AsyncCancel`.
- Backpressure: full handoff is not a dropped command. It is either paused
  accept, shed/close with counter, or explicit degrade policy.

The current `handle_tcp_accept` accepts, registers a connection, emits a stringy
`connect` event, and immediately arms recv on the same ring
([`handle_tcp_accept`](../src/uring.rs#L4388)). In the target design, that is
only the single-ring fast path. A listener ring can instead classify and transfer
ownership before any recv is armed.

## Fs Domain

The fs domain should not be designed as only `fs/promises`. That would reproduce
the same mistake as the current TCP-only framing. It should be designed as the
Node filesystem domain, with `fs/promises` as one handle shape.

Fs domain responsibilities:

- One-shot metadata and namespace ops: `Statx`, `OpenAt`/`OpenAt2`, `Close`,
  `UnlinkAt`, `RenameAt`, `MkDirAt`, `LinkAt`, `SymlinkAt`, `Fsync`,
  `Ftruncate`, xattr get/set where available.
- Stream ops: `Read`, `ReadFixed`, `Write`, `WriteFixed`, bounded linked chains,
  and JS stream backpressure.
- Kernel-side movement: `Splice` for `copyFile`-style paths where possible.
- Fallback syscalls: chmod/chown/utimes/readdir/realpath/readlink/listxattr and
  other missing opcodes, surfaced as fallback in capabilities and stats.
- Request slab: path CStrings, output structs, fixed-buffer leases, offsets,
  stream windows, and cancellation state keyed by request id.
- File handles: fd ownership belongs in the fs registry, with fixed-file slots
  available per fs ring where useful.

The aggressive first fs milestone should include streams, not just `stat`.
`stat` proves request correlation, but `createReadStream` proves the runtime's
completion bus, fixed-buffer pool, BufferLease, and backpressure model. If the
architecture cannot host `createReadStream` cleanly, it is not the right
architecture for Node.

## Future Domains Are Not Scope Creep

The runtime boundary should make these domains natural later:

| Domain | io_uring primitives | JS surface direction |
|---|---|---|
| `timer` | `Timeout`, `TimeoutRemove`, `TimeoutUpdate`, linked timeouts | timers/promises, cancellation, deadlines for other domains |
| `poll` | `PollAdd`, `PollRemove`, `EpollCtl`, `EpollWait`, inotify fd polling | watchers, legacy fd bridge, app-owned fd readiness |
| `sync` | `FutexWait`, `FutexWake`, `FutexWaitV` | high-performance cross-thread coordination behind runtime internals first |
| `process` | `WaitId`, pidfds when available through fds | child-process wait integration |
| `device` | `UringCmd16`, `UringCmd80` | opt-in advanced device/domain plugins |
| `copy` | `Splice`, pipes, fixed files | zero-copy file/socket transfer |

These are not promises to implement immediately. They are constraints on the
domain trait. If adding `timer` later requires violating the runtime/domain
boundary, the boundary was wrong.

## Node Surface Strategy

The package should move toward three layers of JS surface:

| Surface | Purpose | Compatibility posture |
|---|---|---|
| `ferrings/runtime` | Explicit runtime construction, diagnostics, topology, capability reports | New API, can be ferrings-specific |
| `ferrings/net`, `ferrings/fs/promises`, `ferrings/fs` | Node-shaped modules backed by the runtime | Should track Node behavior closely |
| Optional register/loader hook | Controlled replacement or shadowing of built-in `node:net` / `node:fs` for experiments | Must be opt-in and loud |

Do not silently monkey-patch builtins. The audacious goal is drop-in semantics,
not surprising process-global mutation. The proof should be conformance tests
that run the same scenarios against Node builtins and ferrings surfaces.

`worker_threads` should be treated as a surface and lifecycle question, not an
afterthought. The runtime can be driven by native Rust threads first. It should
still have a handle model that can be proxied to a worker thread, transferred as
a control handle, or observed from multiple JS isolates without violating ring
single-issuer rules.

## Target Source Shape

This tree intentionally differs from [`structure.md`](./structure.md) where the
bolder runtime model needs different names.

```text
src/
  lib.rs

  napi/
    mod.rs
    runtime.rs          // RuntimeHandle, topology config, diagnostics
    net.rs              // Node-shaped net classes and compatibility facade
    fs.rs               // fs/promises and fs stream handles
    completion.rs       // CompletionHandle, JS handle maps, TSFN bridge
    buffer.rs           // BufferLease and finalizer/release bridge
    options.rs
    info.rs
    caps.rs

  runtime/
    mod.rs
    op.rs               // op tag allocator, user_data packing, request ids
    ring.rs             // Ring, RingId, RingCtx, queue geometry
    flavor.rs           // compat/taskrun/sqpoll/zcrx/iopoll builders
    executor.rs         // N rings on M executor tasks
    driver.rs           // driver family keyed by flavor, not one blocking loop
    ledger.rs           // BGID, memlock, fixed buffers, fixed files
    completion.rs       // native completion bus and delivery batching
    command.rs          // command source + eventfd or msg_ring wake plumbing
    stats.rs
    caps.rs
    buffers/
      provided.rs
      fixed.rs
      zcrx.rs
      lease.rs

  domain/
    mod.rs              // Domain trait and registration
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
      builders.rs
      stream.rs
      stat.rs
      fallback.rs
    timer/
    poll/
    sync/
    process/

  zcrx/
    abi.rs              // low-level ABI pieces if kept separate from buffers/zcrx
    probe.rs
```

The important change is that `topology/` is not a layer above `runtime`; it is a
runtime concern. Handoff and routing live in `domain/net` because they are socket
domain behavior. Resource accounting and ring placement live in `runtime` because
all domains use them.

## Attack Plan: Try The Destination First

The planning rule:

> For each north star, attempt the strongest viable form first. A fallback is
> acceptable only after the aggressive form produces a concrete failure, missing
> capability, unacceptable measurement, or unmanageable correctness risk. The
> fallback remains behind the same interface and reports itself.

Concrete vertical cuts:

1. **Runtime spine with modern ring flavor.** Build `runtime::{ring,flavor,op,
   ledger,stats}` beside `src/uring.rs`. Attempt `taskrun` rings first and fall
   back to `compat` through capability reporting. Move BGID allocation and
   completion scratch reuse into the spine early.
2. **Current TCP as a domain without changing the public API.** Port the existing
   TCP server onto `Domain` + `CompletionBus` while preserving `createTcpServer`
   and benchmark behavior. The compatibility facade can still emit `eventType`
   strings; the native bus should not.
3. **BufferLease spike on recv.** Attempt pbuf-slot-backed external JS buffers
   with explicit `release()` and finalizer fallback. If this fails, keep the
   lease interface and implement `copy-on-pressure` or `compat-copy` behind it.
4. **MsgRing handoff spike.** Build listener-to-pool transfer with
   `MsgRingSendFd` and fixed-file tables first. If kernel semantics, fixed-slot
   setup, or target support fail, drop to mpsc+eventfd behind the same
   `Handoff` trait with counters.
5. **Fs stream before fs completeness.** Implement enough fs to prove `stat`,
   `open`, `read stream`, `write`, and `close` through the request slab,
   fixed-buffer pool, completion bus, and BufferLease. Add breadth after the
   stream path is sound.
6. **Node-shaped surfaces and conformance harness.** Add `ferrings/fs/promises`
   and `ferrings/fs` as adapters over the same fs domain. Build tests that run
   selected Node builtin scenarios against ferrings.
7. **Executor multiplexing.** After one-ring-per-thread works on the runtime,
   drive multiple idle rings from one executor to prove isolation does not have
   to mean idle thread count. Keep dedicated executors as a topology choice.

This is not a plea to rewrite everything at once. It is a refusal to make safe
intermediate APIs load-bearing when they point away from the destination.

## Fallback Policy

Fallbacks are part of the architecture, but they are not the architecture.

| Aggressive path | Fallback | Required reporting |
|---|---|---|
| `taskrun` / `sqpoll` ring flavor | `compat` blocking ring | `ring.flavorRequested`, `ring.flavorActive`, probe error |
| pbuf/fixed/ZCRX `BufferLease` | copy-backed lease | bytes copied, reason: compat/pressure/finalizer hazard |
| `MsgRingSendFd` handoff | mpsc+eventfd handoff | handoff mode, failures, saturation policy counters |
| fixed fd tables | raw fd ops | fixed table size, install failures, raw-fd fallback count |
| io_uring fs opcode | syscall fallback | per-op backend and fallback latency |
| inline fallback syscall | fallback worker pool | queue depth, spill count, blocked duration |

Silent fallback is a bug. Fatal fallback can be a user policy, but it must be a
policy the user selected.

## Invariants

These are stricter than the directory layout.

- **A ring owns its registered resources.** pbuf slots, fixed buffers, ZCRX
  packets, and fixed-file slots do not cross rings without an explicit runtime
  transfer protocol.
- **An fd has exactly one closing owner.** Handoff has one atomic ownership
  boundary. The source ring never closes after transfer; the target never uses
  before receipt.
- **A request registry entry is dropped exactly once.** Completion, cancel,
  shutdown, and JS handle abandonment must converge on the same cleanup path.
- **A leased buffer slot is either live in JS or available to the kernel, never
  both.** Generation ids guard stale finalizers and double release.
- **The TCP fast path does not branch on inactive domains.** A runtime with only
  the net domain loaded does not execute fs or plugin checks per packet.
- **Backpressure is explicit at every bounded edge.** Command queues, TSFN queues,
  handoff queues, SQ depth, CQ depth, slot pools, and JS streams each have named
  pause/shed/copy/fail behavior.
- **Capability reports describe active behavior.** "Supported by kernel" and
  "used by this ring" are different facts.
- **The runtime compiles without built-in domains.** Domain-blindness is tested by
  keeping runtime types free of socket, path, Promise, and JS facade types.

## What This Keeps From The Existing Docs

The earlier architecture has good bones:

- Ring/worker/domain is the right split, but `executor` must be inserted so
  worker does not mean one thread driving one ring.
- The op-tag/token/registry triad is exactly right, but request ids should power
  streams as well as one-shot requests.
- Resource managers for BGID, memlock, fixed files, and stats are correct, but
  they belong to a ring-count-aware runtime ledger.
- Allocation discipline remains urgent. Completion scratch reuse and typed event
  discriminators should land before multiplying rings.
- Per-ring failure isolation, fast TCP behavior, and honest reporting remain
  non-negotiable.

The earlier architecture is too timid mainly where it treats ZCRX, zero-copy JS,
`MsgRingSendFd`, fs streams, and Node drop-in behavior as later options. They are
destination-shaping constraints and need to be attempted early.

## Open Research That Gates Architecture

These are not generic benchmark questions. Each can invalidate an architectural
choice.

| Question | Attempt first | Fallback if it fails |
|---|---|---|
| Can NAPI safely expose pbuf/fixed/ZCRX memory as external Buffers with explicit release and finalizer fallback? | Build `BufferLease` spike. | Keep lease API, use copy-backed leases, count copies. |
| Do `single_issuer` + `defer_taskrun` improve or preserve current TCP latency/throughput on target kernels? | Make `taskrun` the default candidate ring flavor. | Downgrade to `compat`, report active flavor. |
| Is SQPOLL useful for any tier after CPU cost is included? | Enable by topology policy and measure admin/high/bulk separately. | Keep as opt-in ring flavor. |
| Does `MsgRingSendFd` provide correct, cheap handoff with fixed-file tables? | Implement direct handoff path first. | Use mpsc+eventfd handoff behind same trait. |
| Can one executor drive several mostly idle rings without losing isolation? | Multiplex idle admin/high/normal/bulk rings. | Dedicated executor per ring for tiers that need it. |
| Can fs streams use fixed-buffer leases and completion windows cleanly? | Build `createReadStream` before broad fs coverage. | Keep streams copy-backed until lease safety is proven. |
| Can ferrings match enough Node `fs`/`net` behavior to be a drop-in candidate? | Build conformance harness from Node-facing examples. | Expose explicit `ferrings/*` modules only until gaps close. |

## Decision Summary

The destination architecture is:

> ferrings is a domain-blind, ring-count-aware io_uring runtime for Node.js. A
> process-scoped runtime owns resource ledgers, ring flavors, executors,
> capability reports, and a request-id-correlated completion bus. Domains such as
> net and fs plug into that runtime with op-tag ranges, registries, SQE builders,
> and dispatch tables. JS observes completions through Promise, stream,
> subscription, and diagnostics handles. Modern ring flavors, `MsgRingSendFd`,
> fixed files, and zero-copy BufferLease are attempted directly, with explicit
> fallbacks and counters. Node-compatible surfaces are the product target; net
> and fs are the first hosted domains, not the boundary of ambition.

If that sounds larger than the current package, good. The current package has
already proved that Node can benefit from a native io_uring engine. The next
architecture should be worthy of that proof.
