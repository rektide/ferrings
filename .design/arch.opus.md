# ferrings: the io_uring runtime for Node.js

A third, advisory architecture document. It takes the bones of
[`architecture.md`](./architecture.md) (Ring/Worker/Domain, op-tag/token/
registry, source/sink) and the reframe in [`arch-review.glm.md`](./arch-review.glm.md)
(runtime not library; try-big-things-first; flavor axis; executor; zero-copy;
unified sinks; opcode space; drop-in) as correct, and goes past both where they
stop short or leave a tension unresolved. None of the markdown in `.design/` is
authoritative; this included. It earns its place by being **more concrete, more
connected, and honest about the hard parts** than what it builds on.

What this doc adds over its two predecessors:

- It **collapses the review's six north stars into one central mechanism** plus
  a small number of cross-cutting concerns, because three of the six are the
  same mechanism wearing different clothes.
- It **resolves the tensions the review names but leaves open**: how ring flavor
  and the executor actually interact (they are not orthogonal); where the
  failure-isolation cost of thread-sharing really lands; what the runtime/domain
  seam precisely is.
- It **corrects two of the review's mechanism choices** against what the kernel
  and the crate actually offer: `ReadMulti` (multishot read) instead of
  `IOSQE_IO_LINK` chains for streams, and copy-on-pressure hybrid recycle
  instead of pure pbuf-region-backed buffers.
- It **adds three first-class concerns both docs miss**: cancellation
  (`AbortSignal`/`destroy`/timeout, everywhere), transparent fallback (the
  honest form of "drop-in"), and observability as a product surface.
- It makes try-big-things-first **operational** by giving each bold bet a
  concrete kill-criterion, not just "fall back on demonstrated failure."

## What is actually true today (verified, not assumed)

Grounding first, because the boldness has to stand on facts. Checked against the
tree and the vendored crates at the time of writing:

| Claim | Status | Evidence |
|---|---|---|
| The driver is the blocking 2019 model | **true** | `wait_for_completions` = `submit_with_args(1, 100ms)` ([uring.rs:6171](../src/uring.rs#L6171)) |
| The modern flavor is already in-tree, but only for ZCRX | **true** | `build_zcrx_ring` = `single_issuer + defer_taskrun + CQE32` ([uring.rs:2153](../src/uring.rs#L2153)) |
| Every flavor flag is available | **true** | io-uring 0.7.12 exposes `setup_sqpoll(_cpu)`, `defer_taskrun`, `single_issuer`, `coop_taskrun`, `attach_wq`, `no_sqarray`, `submit_all`, `taskrun_flag` |
| A multishot **read** opcode exists | **true** | `opcode::ReadMulti` (alongside `RecvMulti`, `AcceptMulti`) — the stream primitive the review didn't use |
| Cancellation + future-domain opcodes exist | **true** | `AsyncCancel`, `MsgRingSendFd`, `MsgRingData`, `EpollCtl`, `FutexWait/Wake`, `Timeout`, `WaitId`, `PollAdd` |
| napi can hand JS external memory with a finalizer | **true** | napi 3.9.4 + `napi8`; finalizers run on the **JS thread**, which is load-bearing below |
| recv copies once into a fresh `Vec` per completion | **true** | `consume_recv` ([uring.rs:1714](../src/uring.rs#L1714)) → `Buffer::from(data)` ([uring.rs:4883](../src/uring.rs#L4883)) |

Two facts reshape the architecture more than the review realized: **`ReadMulti`
exists**, and **napi finalizers run on the wrong thread for recycle**. Both are
developed below.

## The reframe, accepted and sharpened

ferrings is the **io_uring runtime for Node** — a multi-ring, multi-domain
substrate that others build I/O on, not a faster net/fs library. The review is
right. The sharper one-sentence form:

> A **runtime layer** owns rings (each with a *flavor*), executors (which map
> rings onto threads), a streaming buffer substrate, and the cross-cutting
> machinery (handoff, cancellation, backpressure, observability, resource
> budgets). A **domain layer** plugs in as dispatch-table + registry + sink +
> op-range. The runtime is **domain-blind**; domains are **topology-blind**.
> net and fs are the first two reference domains; the opcode space is the
> mandate.

That invariant pair — *runtime domain-blind, domains topology-blind* — is the
honest replacement for [`architecture.md`](./architecture.md)'s over-reaching
"core is ring-count-blind." The runtime obviously knows how many rings exist;
that is its whole job. What is genuinely testable and load-bearing is that the
runtime compiles and runs with **zero** domains, and a domain author **never
names a ring, a thread, a flavor, or an executor** — they describe behavior, and
the runtime schedules it. That is what makes domains a real public extension
point rather than a name for "the two transports we shipped."

## The central synthesis: one streaming substrate

The review lists "zero-copy to JS `Buffer`" (#1) and "stream-native sinks" (#4)
as two separate north stars, and proposes pbuf-region-backed buffers for the
first and linked SQE chains for the second. They are the **same mechanism**, and
the crate already has the right primitive for it.

**The streaming substrate = a multishot op feeding a provided-buffer ring, whose
slots back JS Buffers directly, recycled on a demand signal.** Spelled out:

- **One ingestion primitive.** Net connection recv already uses multishot recv
  into the provided-buffer ring (`RecvMulti` + `ProvidedBufferRing`,
  [uring.rs:1461](../src/uring.rs#L1461)). File read streams use the same shape
  with `ReadMulti`. A single op produces a stream of completions, each handing
  back a buffer id — no per-op resubmit, no userspace reorder buffer, kernel
  preserves order. This is strictly better than the review's `IOSQE_IO_LINK`
  chains, which fix a *count* of reads up front (you don't know a stream's
  length), fail-fast the whole chain on one error, and remove flow control. A
  multishot read is the demand-driven stream; linked chains are not.

- **One zero-copy boundary.** The buffer id names a slot in the mmap'd
  pbuf-ring region. Instead of `consume_recv` copying that slot into a fresh
  `Vec` ([uring.rs:1714](../src/uring.rs#L1714)), hand JS an external `Buffer`
  pointing **into the slot** (napi external buffer + finalizer). Zero-copy from
  NIC/disk to JS, for both net recv and fs read, falls out of the same
  substrate. This is the review's stage-3, but reached as a property of the
  streaming substrate rather than as a separate buffer-pool project.

- **One recycle path — and here is the consequence both docs miss.** The slot
  must be returned to the kernel (`recycle(bid)`, [uring.rs:1764](../src/uring.rs#L1764))
  before reuse. Under the modern flavor (single-issuer + defer-taskrun), **only
  the ring's owning thread may submit the re-provide SQE.** But napi finalizers
  run on the **JS thread**. So the finalizer *cannot* recycle the slot directly
  — it must enqueue "recycle bid N" back to the worker over the existing eventfd
  command channel ([uring.rs:4040](../src/uring.rs#L4040)). The buffer lifecycle
  is therefore **welded to the command/source abstraction**: the same channel
  that carries JS→worker sends carries finalizer→worker recycles. This is not a
  detail; it means the command channel is on the zero-copy hot path and its
  capacity and batching directly bound how many JS Buffers can be outstanding.

So net recv, fs read streams, zero-copy-to-`Buffer`, and the command channel are
**one subsystem**, not four north stars. Build the substrate once; both domains
and both north stars ride it.

### The hard part, named with a kill-criterion

The bounded-slot starvation the review hand-waves is real: JS holds external
Buffers → slots can't recycle → the kernel's multishot op stalls for lack of
buffers (a `recv_buffer_starvation`, already a counter,
[uring.rs:6052](../src/uring.rs#L6052)). GC finality is non-deterministic and
arrives *after* the pressure, not before. Pure stage-3 (the review's
prescription) will starve under load.

The honest design is **copy-on-pressure hybrid**, not pure zero-copy:

- Default: zero-copy external `Buffer` into the slot, eager-recycle on an
  explicit JS `done()` (cooperative consumers), finalizer-recycle as the
  forgetful fallback.
- When free slots cross a low-water mark, the worker switches that completion to
  **copy-into-heap-`Buffer` and recycle the slot immediately** — trading the
  copy (Gap 3's cost) for liveness exactly when liveness is threatened. This is
  the current behavior used as a pressure valve, not the default.
- Slot pressure is observable and is a backpressure source (below).

**Kill-criterion for the bold form:** if, under the benchmark harness, the
copy-on-pressure valve fires on more than a small fraction of completions at
target load — i.e. the zero-copy path is rarely actually taken because consumers
hold buffers — then the external-buffer machinery is net negative and the
fallback (registered-buffer recv with a recycled `Vec` freelist, alloc.md Gap 3
option 2) becomes the default. The bet is attempted directly; this is the signal
that retires it.

## Ring flavor and the executor are coupled, not orthogonal

The review treats ring *flavor* (§1) and the *executor* (§2) as independent
axes. They are not, and pretending so produces an unbuildable scheduler. The
coupling, from the kernel semantics:

- **defer-taskrun requires single-issuer.** A single-issuer ring may be
  submitted to and reaped from by exactly **one** thread, ever. So one thread
  may own *many* single-issuer rings, but a ring may **not** migrate between
  threads or be driven by two. The modern flavor and "N rings on M threads" are
  compatible *only* in the M=1-per-ring-owner direction: many rings per thread,
  never one ring per many threads.
- **SQPOLL already has a thread** — the kernel poller. An "SQPOLL ring driven by
  a userspace thread" is nearly a contradiction: the userspace side mostly just
  writes SQEs and reaps CQEs, optionally `IORING_ENTER_SQ_WAKEUP` if the poller
  slept. So an SQPOLL ring's *userspace* cost is near zero, which is exactly why
  it suits an idle latency tier — but it spends a kernel thread, so it does not
  scale to many tiers.
- **attach_wq** lets rings in one executor share the kernel async-worker pool,
  bounding kernel-side thread proliferation when one executor owns several
  rings.

Therefore the executor is not "N rings on M threads, freely." It is:

> An **executor** owns one thread (or a small pinned set) and drives a set of
> rings whose flavors are *compatible with that thread being their sole
> issuer*. Its **poll strategy is derived from the flavors of its rings**:
> all-SQPOLL → the thread can sleep on an eventfd and barely runs; mixed
> blocking/defer → the thread multiplexes them with a single `submit_with_args`
> across the set; ZCRX → its own executor (single-issuer, CQE32, NIC-bound).

This makes the attractive topology real and correct: admin/high/normal/bulk
priority tiers as **four rings on one executor thread** (each a distinct
single-issuer ring with its own budget and BGID), instead of four idle threads
each parked on its own 100 ms timeout ([multi-ring.md](./multi-ring.md)
§allocation-gaps-compound). Isolation comes from the rings + budgets; the thread
is shared.

### The failure-isolation cost, stated honestly

Sharing a thread across tiers **reduces** failure isolation: a panic in the
executor thread takes down every ring it drives. The review waves this away
("isolation comes from budgets"); that is only true for *resource* isolation,
not *failure* isolation. The honest design makes it a **knob**:

- `isolation: "thread"` — the ring gets its own executor (max failure
  isolation; admin tier wants this).
- `isolation: "shared"` — the ring joins a shared executor (resource-isolated,
  failure-coupled; fine for the bulk tiers that already tolerate shedding).

So the executor is the place where the deployment explicitly trades thread count
against failure-blast-radius, per tier. That trade is the entire point of the
abstraction, and it must be visible, not implicit.

## Sinks: request-id correlation + a demand signal (not linked chains)

The review's unification — three JS handle shapes over one request-id-correlated
channel — is right and is kept. The correction is *how ordering and flow control
work*. Not `IOSQE_IO_LINK`; **demand**.

Every request carries a `request_id` in the token field; JS holds a
`Map<request_id, handle>`; completions carry the id back. On top of that:

| Handle | JS shape | Settle | Flow control | Ingestion |
|---|---|---|---|---|
| one-shot | `Promise` | first CQE | n/a | single op |
| finite stream | `ReadableStream` / async iterator | terminal CQE (0-byte / EOS) | `highWaterMark` → pause/resume | `ReadMulti` / sequential reads |
| infinite stream | subscribe / emitter | never (until close/cancel) | consumer pull | `RecvMulti` |

Ordering is the kernel's (a multishot op delivers in order); **flow control is
the handle's demand signal**, propagated back to the worker as: stop re-providing
buffers / stop re-arming the multishot op when the consumer is behind, resume
when it drains. A net connection is just the infinite-stream specialization — a
recv stream that never terminates — which dissolves
[`architecture.md`](./architecture.md)'s "fire-and-forget vs Promise" binary, as
the review wanted, but grounds it in the demand-driven multishot mechanism
rather than in linked chains that have no flow control at all.

## Cancellation is first-class (both predecessors miss this)

A Node-faithful runtime must cancel: `fs/promises` takes an `AbortSignal`,
`stream.destroy()` tears down a read, a timeout abandons an op. The crate has
`AsyncCancel`; ferrings uses it nowhere today, and both prior docs mention it
only for peek-routing.

Cancellation rides the same triad: a `request_id` *is* the cancellation handle.
`cancel(request_id)` submits `AsyncCancel` against the in-flight SQE (found via
the domain's registry), and the completion settles the handle as aborted and
frees the registry entry. This touches three layers and must be designed across
them from the start, because retrofitting cancellation into a registry that
assumed one-shot completion is exactly the kind of unwind the try-big posture
exists to avoid:

- **op/registry** — every in-flight op is addressable by id and cancellable;
  the registry tracks "cancel requested" to handle the cancel/complete race.
- **sink** — every handle shape has an aborted terminal state.
- **multishot interaction** — cancelling a multishot op (a stream) stops the
  stream; cancelling a one-shot races its single completion.

Cancellation is also the substrate for timeouts (a `Timeout` op linked to the
request) and for handoff-abort. It is not a feature; it is a property the
registry either has on day one or has to be torn apart to gain.

## "Drop-in" is honestly "transparent acceleration with uniform fallback"

The review names `node:net`/`node:fs` drop-in as a north star and
[`structure.md`](./structure.md)'s `fs-promises.js` as a "polyfill." But
[`fs.md`](./fs.md) itself documents that chmod/chown/utimes/readdir/realpath
have **no io_uring opcode**, and net has no TLS. A drop-in that silently can't do
half of `node:fs` is not a drop-in.

The honest and *more powerful* framing: ferrings is a **transparent acceleration
layer**. The public surface is API-identical to `node:fs`/`node:net`; each
operation is io_uring-accelerated where an opcode wins and **transparently falls
back to the ordinary syscall/libuv path where it does not**, with the capability
surface reporting which is which. This is strictly better than "polyfill"
because it is achievable in full, it degrades gracefully on older kernels, and it
turns the fallback list in [`fs.md`](./fs.md) from an embarrassment into a
designed seam (`fs/fallback.rs`, a domain's "no-opcode" arm). The runtime's job
is to make the accelerated and fallback paths indistinguishable to the caller
and *distinguishable* to the operator (via observability).

## Domains as a public extension point

net and fs are reference implementations of a `Domain` trait. The trait is
exactly the four things the triad already implies:

```
trait Domain {
    op range        // its slice of the op-class byte (net 1..16, fs 16..48, ...)
    dispatch(cqe)   // given (op, token, result, flags), advance state
    registry        // token → per-op/per-conn state; cancellable; cleaned on completion+shutdown
    sink            // how completions reach JS (handle shapes above)
    fallback(op)    // the no-opcode arm (transparent fallback)
}
```

A domain never sees a ring, a thread, a flavor, or the executor. The runtime
maps it onto rings. That is what lets the opcode space be the mandate rather than
a slogan: **timers** (`Timeout`/`TimeoutRemove`), **signals/child-process**
(`WaitId`), **cross-thread sync** (`FutexWait/Wake`, for lock-free structures
shared with JS via `SharedArrayBuffer`), and an **epoll-bridge** (`EpollCtl` +
`PollAdd`, to fold legacy fd-based libraries onto the ring) are all future
domains on the same substrate, with the same isolation, pooling, stats, and
cancellation, written by anyone — an io_uring SDK for Node, not two fast
libraries.

## Cross-cutting concerns, unified

The prior docs scatter these per-feature. A runtime states them once.

**Backpressure — one vocabulary at every bounded edge.** Each edge is a bounded
resource with a saturation policy ∈ {block-producer, shed-with-counter,
degrade-tier}: pbuf-ring slots (zero-copy pressure → copy-on-pressure or pause
re-arm), SQ depth, the command channel (caps outstanding JS Buffers and sends),
the handoff channel (a full one is a *leaked fd*, [multi-ring.md](./multi-ring.md)
§handoff-backpressure, never a silent drop), stream demand (`highWaterMark`), and
the event/completion queues. One policy enum, applied per edge, reported per
edge.

**Resource budgets — process-scoped allocators in the runtime.** BGID allocator
(retire hardcoded `BGID = 7`, [uring.rs:30](../src/uring.rs#L30) — the cheapest
unblock for any second ring), `RLIMIT_MEMLOCK` budget accounted across all rings
so over-subscription is a startup error not a runtime surprise
([multi-ring.md](./multi-ring.md) §locked-memory), fixed-file tables for
handed-off fds, and stats. These are the review's "core's unavoidable ring-set
awareness," correctly placed in the runtime layer with no pretense of purity.

**Observability — a product surface, not a counter dump.** A substrate others
build domains on must be introspectable: per-ring/per-executor/per-domain/per-op
counters, in-flight op count and registry depth, slot pressure and recycle
latency, command-channel and handoff saturation, **and the accelerated-vs-
fallback ratio per op** (so an operator can see ferrings silently running readdir
on a syscall). `TransportStats` is already `Arc`'d and folded into `ServerInfo`
([uring.rs:814](../src/uring.rs#L814)); generalize it to this. Observability is
how the transparent-fallback and copy-on-pressure honesties become *operator-
visible*, which is the only way they stay honest.

## The bold bets, each with a kill-criterion

try-big-things-first is right but under-specified in the review ("fall back on
demonstrated failure" never defines failure). Made operational — attempt the
aggressive form directly, and pre-commit the signal that retires it:

| Bet (aggressive form) | Fallback | Kill-criterion (the signal to fall back) |
|---|---|---|
| Modern flavor (single-issuer + defer-taskrun) as the **default** ring | Blocking/plain ring | Kernel rejects the flavor on a target kernel, or it regresses the README benchmark vs plain |
| **SQPOLL** for the latency/admin tier | Eventfd-woken blocking | SQPOLL's kernel-thread cost outweighs the wakeup latency win at the tier's actual load |
| Zero-copy pbuf-slot `Buffer` (copy-on-pressure hybrid) | Recycled-`Vec` freelist (alloc.md Gap 3.2) | Copy-on-pressure valve fires on a large fraction of completions at target load |
| **`MsgRingSendFd`** handoff | `TcpCommand::Handoff` over mpsc+eventfd | `MsgRingSendFd` is not measurably cheaper than mpsc on target kernels |
| N tiers as **N rings on one executor** | Thread-per-ring | Shared-executor failure-coupling is unacceptable for the tier (→ `isolation: "thread"`) |
| `ReadMulti` streaming reads | Sequential demand-driven reads | Multishot read mis-orders or over-reads past `highWaterMark` uncontrollably |

The rule: a fallback is a *contingency*, never a *default*. A staged plan that
ships the safe form first must justify each stage against "does this entrench a
design we then have to unwind?" The copy-based recv, the blocking driver, and
thread-per-ring are precisely the three things that would entrench if shipped as
defaults — so they are the three the substrate must attempt to leapfrog first.

## Roadmap: substrate-first, then domains ride it

Reorder [`architecture.md`](./architecture.md)'s phases around the central
synthesis. Structural reorg stays phased (it is reversible); feature work leads
with the aggressive form.

- **Phase 0 — alloc discipline + BGID allocator.** Land [`alloc.md`](./alloc.md)
  Gap 1/2 and retire `BGID = 7` in the current tree. Both are preconditions for
  *any* second ring or higher request rate; neither entrenches anything.
- **Phase 1 — carve the runtime by code motion.** Pull the engine into a
  `runtime`/`core` layer (ring, op packing, buffers, command channel, stats,
  error), ZCRX and caps into their own modules — no behavior change
  ([structure.md](./structure.md) §migration).
- **Phase 2 — flavor axis + executor + driver-from-flavor.** Make ring flavor
  first-class, default to single-issuer+defer-taskrun, introduce the executor
  (poll strategy derived from flavor), and collapse the six worker bodies into
  the flavor-keyed driver family. This is the keystone and the one behavior-
  bearing reorg; guard with the transport suite. ZCRX stops being special here.
- **Phase 3 — the streaming substrate.** Build multishot + pbuf-ring + zero-copy
  external `Buffer` + command-channel recycle + slot-pressure backpressure, as
  one subsystem, *before* either domain consumes it. Retrofit net recv onto it
  (proves it on a known workload). This is the hardest and highest-leverage
  bet; everything downstream rides it.
- **Phase 4 — the `Domain` trait + cancellation, with net as the reference.**
  Re-express net as a `Domain` (dispatch + registry + sink + fallback) with
  cancellation built into the registry from the first line. The trait is only
  proven once a real domain fits it without special-casing.
- **Phase 5 — fs domain, leading aggressive.** Reads/writes ride the streaming
  substrate (zero-copy, `ReadMulti`) from day one; one-shots use the promise
  handle; no-opcode ops use the transparent-fallback arm. Not "stat first, defer
  fixed buffers" — the substrate already exists, so fs uses it immediately
  ([fs.md](./fs.md), inverted by try-big).
- **Phase 6 — topology + executors-as-deployment.** Handoff (`MsgRingSendFd`
  direct), listener/pool split, per-tier executors with the isolation knob, the
  full observability surface. The priority-tier product, on the substrate the
  earlier phases built.

The shape: Phases 0–2 convert two monoliths into a runtime; Phase 3 is the spine;
Phases 4–6 are domains and topology riding it. The audacity is front-loaded into
the spine, which is correct — the spine is the thing that, built timidly,
entrenches the most.

## How this maps to the source tree

A delta to [`structure.md`](./structure.md), not a replacement; that doc holds
the full per-module layout. The reframe renames `core + topology` into one
`runtime/` layer and elevates the streaming substrate and the `Domain` trait:

```
src/runtime/        // domain-blind, ring-set-aware (the honest seam)
  ring/             //   flavor axis: blocking | sqpoll | defer+single | zcrx
  executor/         //   threads × rings; poll strategy derived from flavor; isolation knob
  driver/           //   flavor-keyed driver family (replaces the six run_*_inner)
  stream/           //   THE substrate: multishot + pbuf-ring + external Buffer + recycle
  command/          //   eventfd channel — now also the recycle path (load-bearing)
  cancel/           //   AsyncCancel by request_id; cancel/complete race
  handoff/ routing/ backpressure/   // topology (per-tier executors, MsgRingSendFd)
  budget/           //   BGID allocator, memlock accounting, fixed-file tables
  observe/          //   per-ring/domain/op stats incl. accel-vs-fallback ratio
  caps/ zcrx/       //   capability + probe; zcrx registration (a flavor, not an exception)
src/domain/         // topology-blind extension point
  mod.rs            //   the Domain trait: op-range + dispatch + registry + sink + fallback
  net/              //   reference domain: listener, pool, connection, http, echo
  fs/               //   reference domain: ops on the substrate + transparent fallback
src/napi/           // FFI: objects, server/fs classes, the three JS handle shapes
```

JS side: `lib/fs-promises.js` and `lib/net.js` become **transparent-acceleration
backends** for `node:fs`/`node:net` (API-identical, fallback-aware), holding the
`Map<request_id, handle>` and the `done()`/finalizer recycle signals — the JS
half of the streaming substrate and the cancellation registry.

## Invariants (kept, plus two the boldness demands)

The three from [`architecture.md`](./architecture.md) §invariants still bind:
per-ring **failure isolation** (now an explicit executor knob, not a free
property), the **fast path stays fast** (Phase 0 protects it before reorg; the
flavor default must not regress it), and **honest capability reporting**. Two
more, demanded by the bold bets:

- **No silent slot starvation.** The zero-copy path may never deadlock the recv
  stream for want of buffers; the copy-on-pressure valve and slot-pressure
  backpressure are not optional — they are the price of attempting zero-copy at
  all.
- **Fallback is invisible to the caller, visible to the operator.** Transparent
  acceleration that hides *which* path ran from observability is dishonest; the
  accel-vs-fallback ratio is a required counter, not a nice-to-have.

## Open questions that gate the architecture

Beyond the kill-criteria table, the genuinely unresolved ones:

- **Does the modern flavor regress the established fast path?** ferrings' numbers
  come from the blocking driver; single-issuer+defer-taskrun is best practice
  *in general* but must be proven on *this* workload before it is the default.
  This is the one bet that could undermine the existing product, so it is
  measured first.
- **Is the command channel fast enough to be the recycle path?** Welding recycle
  to the eventfd channel is elegant but puts it on the zero-copy hot path; if it
  bottlenecks, recycle needs its own lighter-weight back-channel (a lock-free
  bid ring the finalizer writes and the worker drains without an eventfd hop).
- **One executor poll-loop across mixed flavors, or one loop per flavor class?**
  Mixing a blocking ring and a defer-taskrun ring on one thread may force the
  worse wait semantics on both; the executor may need to group rings by flavor
  class internally.
- **Does `worker_threads` map onto the executor?** A natural question once the
  executor exists: is a Node `worker_thread` one executor, with rings and
  registered buffers shared across the worker boundary? Engaged here as a real
  option, deferred as a Phase-6+ question.

## Cross-references

- [`architecture.md`](./architecture.md) — the skeleton this extends (Ring/
  Worker/Domain, op-tag/registry, layering, roadmap).
- [`arch-review.glm.md`](./arch-review.glm.md) — the reframe this builds on and
  sharpens (north stars, executor, flavor, drop-in, try-big posture).
- [`multi-ring.md`](./multi-ring.md) — handoff, routing, isolation, BGID/memlock.
- [`fs.md`](./fs.md) — fs opcodes, the fallback list (now a designed seam), the
  promise bridge (now one handle shape among three).
- [`alloc.md`](./alloc.md) — the copy boundary (now the substrate's central
  problem) and the per-ring allocation gaps.
- [`structure.md`](./structure.md) — the full source tree this doc deltas.
