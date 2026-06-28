# ferrings: the io_uring runtime for Node

This is my shot at the apex architecture — bolder, more audacious, and more
honest than [`architecture.md`](./architecture.md). Where that doc decomposes
the existing monolith into a tidy six-layer cake and stops, this doc commits
to a destination worth reaching: **ferrings becomes the io_uring runtime for
Node**, a multi-ring, multi-domain substrate that aspires to be the io_uring
*implementation* behind `node:net` and `node:fs` and a platform on which
future I/O domains (timers, signals, sync, an epoll-bridge) are built.

Everything in the `.design/` corpus is advisory, this document included. No
markdown file here is authoritative. This one is offered as the stronger
destination the corpus points at; the reference docs
([`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md),
[`alloc.md`](./alloc.md)), the prior apex ([`architecture.md`](./architecture.md)),
its review ([`arch-review.glm.md`](./arch-review.glm.md)), and the structure
sketch ([`structure.md`](./structure.md)) all inform it and stand as
background. Where they disagree, this doc is the more aggressive position.

## Posture: try the big thing first

One principle governs everything below, including the roadmap:

> **For each commitment, attempt the most aggressive viable form first. Fall
> back only on demonstrated failure, never on unproven-ness. A staged plan
> that ships a safe-but-mildly-wrong version entrenches a design that must
> later be unwound. A failed bold attempt teaches more than a successful timid
> one.**

This is not recklessness. The invariants at the end of this doc (failure
isolation, fast path, honest capability reporting) still bind. It is a bias
for the destination over the staging. The roadmap section restates this as a
concrete sequencing rule and rewrites the phase plan accordingly.

## The thesis, in one paragraph

ferrings is a **multi-ring, multi-domain io_uring runtime for Node.js**.
Rings are first-class resources selected along an explicit *flavor* axis
(blocking / SQPOLL / defer-taskrun+single-issuer / ZCRX), driven by
**executors** that decouple isolation (rings + their budgets) from
parallelism (threads). **Domains** — net, fs, and later timers, signals, sync,
and an epoll-bridge — are pluggable dispatch tables over a unified
opcode/token/registry core. A single **request-id-correlated, link-ordered
emission channel** sits beneath three JS handle shapes (Promise / ReadableStream
/ subscribe), and **zero-copy from NIC/disk to a JS `Buffer`** is the
buffer-pool north star. The surface aim is a drop-in io_uring backend for
`node:net` and `node:fs`.

The bones that make this possible are already in the codebase: the
op-tag/token packing ([`src/uring.rs:6191`](../src/uring.rs#L6191)), the
Arc'd composable stats ([`src/uring.rs:814`](../src/uring.rs#L814)), the
fd-centric model that lets any ring operate on any fd, and crucially a
working modern ring setup (single-issuer + defer-taskrun + CQE32) already in
production on the ZCRX path ([`src/uring.rs:2153`](../src/uring.rs#L2153)).
The job is to generalize what is already there and stop treating the
aggressive forms as exceptions.

## North stars (the contract; layering answers to these, not the reverse)

1. **Zero-copy from NIC/disk to JS `Buffer`.** The copy at
   [`src/uring.rs:4883`](../src/uring.rs#L4883) is the architectural ceiling,
   not a phase-2 optimization. The buffer-pool and sink primitives are
   designed against the pbuf-ring-region-backed `Buffer` from the outset.
2. **Modern ring flavor by default.** `IORING_SETUP_DEFER_TASKRUN` +
   `SINGLE_ISSUER` is the default; SQPOLL is available for latency tiers;
   legacy blocking is the fallback for kernels/configs that cannot. ZCRX is
   the vanguard, not the exception.
3. **Isolation decoupled from threads.** N rings on M threads is expressible.
   Priority and domain isolation come from ring/resource separation, not from
   one-thread-per-ring.
4. **Stream-native emission.** `createReadStream`/`createWriteStream`/
   connection recv are streams; the emission channel is designed for ordered,
   multi-completion delivery from day one.
5. **`node:net` / `node:fs` drop-in.** The surface aim is to *be* the io_uring
   implementation of Node's built-in I/O, not an alternative API.
6. **The whole opcode space is in scope.** net and fs are the first two
   domains; the domain boundary is a public extension point, and
   timers/signals/sync/epoll-bridge are named future domains on the same
   substrate.

Every decision below is one of these six wearing detail.

## What we are working with (honest baseline)

The code today is two files: [`src/lib.rs`](../src/lib.rs) (603 lines, the
NAPI surface) and [`src/uring.rs`](../src/uring.rs) (6700 lines, everything
else). The model is strictly 1 server → 1 thread → 1 ring
([`src/uring.rs:2354`](../src/uring.rs#L2354),
[`src/uring.rs:3029`](../src/uring.rs#L3029)). The driver is the *blocking*
shape: `submit → wait_for_completions (submit_with_args + 100 ms timeout) →
drain → dispatch → re-submit` ([`src/uring.rs:6171`](../src/uring.rs#L6171)).
There are six hand-copied `run_*_inner` worker bodies
([`src/uring.rs:2827–3823`](../src/uring.rs#L2827)). The op-tag space is five
net-only tags ([`src/uring.rs:31–35`](../src/uring.rs#L31)). `BGID = 7` is
hardcoded ([`src/uring.rs:30`](../src/uring.rs#L30)). Completion dispatch
collects into a fresh `Vec` every tick
([`src/uring.rs:3913`](../src/uring.rs#L3913)) and ships `event_type:
"data".to_string()` per event ([`src/uring.rs:4877`](../src/uring.rs#L4877)).

What is already right, and worth keeping as the foundation:

- The **op-tag/token/registry triad**. `user_data` is `(op_u8 << 56) |
  token_u56`; the token correlates a CQE to per-op state. This is the single
  most powerful abstraction in the codebase and generalizes further than
  [`architecture.md`](./architecture.md) claims (see §emission-channel).
- The **fd-centric model**. Any ring can operate on any fd; this is what
  makes multi-ring handoff a bookkeeping problem rather than a kernel
  problem ([`multi-ring.md`](./multi-ring.md) §why-feasible).
- A **working modern ring**. `build_zcrx_ring` already uses
  `setup_single_issuer` + `setup_defer_taskrun` + 64-byte CQEs
  ([`src/uring.rs:2153`](../src/uring.rs#L2153)). The aggressive flavor is
  not research — it is shipping, just on one path.
- **Arc'd composable stats** and a **command-channel + eventfd** wakeup
  pattern that already does the right thing
  ([`src/lib.rs:304`](../src/lib.rs#L304),
  [`src/uring.rs:4040`](../src/uring.rs#L4040)).

What is wrong, and what this architecture replaces: the blocking driver as
default, the 1:1:1 topology as law, the conflation of "worker" with "one ring
on one thread," the copy at the JS boundary, the two-shape sink model, the
treatment of net/fs as the substrate's purpose rather than its first two
tenants, and the silence on Node-platform integration.

## Four core abstractions (not three)

[`architecture.md`](./architecture.md) names Ring/Worker/Domain and the
op-tag triad. This architecture splits **flavor** and **executor** out of
Ring and Worker, because they are independent axes that the prior doc
collapses, and collapsing them forecloses the most valuable topologies.

### 1. Ring — a kernel io_uring plus its registered resources, with a flavor

A Ring is a passive resource: an `IoUring` instance plus its registered
buffers (pbuf-ring / fixed pool / ZCRX area), its fixed-file table slot, its
BGID, its stats. The key addition: **flavor is a first-class axis**, not an
implementation detail.

| Flavor | Setup flags | Driver shape | When |
|---|---|---|---|
| **modern** (default) | `SINGLE_ISSUER` + `DEFER_TASKRUN` | task-run completion, one issuing thread | almost everything |
| **sqpoll** | modern + `SQPOLL(idle)` [+ `SQPOLL_CPU`] | kernel polls SQ; userspace never blocks on submit | latency tiers (admin); high-frequency small ops |
| **zcrx** | modern + CQE32 + ZCRX area/RQ | DMA-region recv, hardware-bound | NIC zero-copy receive |
| **blocking** (legacy) | none | `submit_with_args` + timeout | fallback for kernels/configs that reject the above |

All four are reachable in the crate ferrings already depends on
(`setup_sqpoll`/`setup_sqpoll_cpu`/`setup_defer_taskrun`/`setup_single_issuer`
at `io-uring/src/lib.rs:356–469`; the submit path already handles
`IORING_ENTER_SQ_WAKEUP` for SQPOLL at `submit.rs:152–211`). The modern flavor
is not aspirational — `build_zcrx_ring` ([`src/uring.rs:2153`](../src/uring.rs#L2153))
already ships two of its three ingredients.

The driver loop becomes a **small family keyed by flavor**, not one loop
straining to absorb a divergent ZCRX path. "ZCRX is special" dissolves: it is
one flavor among four, the most aggressive one. Plain rings follow ZCRX's
lead rather than the reverse.

### 2. Executor — owns threads, drives rings; decouples isolation from parallelism

An Executor owns ≥1 threads and drives ≥1 rings. This is the concept
[`architecture.md`](./architecture.md) is missing, and it is the single
change that makes the priority-tier use case
([`multi-ring.md`](./multi-ring.md) §scenarios) not wasteful.

- **Isolation** is a property of ring/resource separation: separate rings
  with separate buffer pools, memlock budgets, and stats. A crashing bulk
  ring does not touch an admin ring's resources.
- **Parallelism** is a property of executor sizing: how many threads drive
  the ring set.

Two extreme topologies, both first-class:

- **One ring per executor (hard isolation).** The 1:1 model, preserved as a
  choice — exactly right when a tier's failure should take only its own
  thread.
- **Many rings on one executor (lean).** One thread drives admin + high +
  normal + bulk rings via a single poll across rings (or `IORING_MSG_RING`
  coordination). Right when the tiers are mostly idle and four threads each
  on a 100 ms timeout is waste.

The current code only knows the first topology and treats it as law. The
executor abstraction makes the second expressible and lets a deployment pick.

An executor may also be a Node `worker_thread` — see §node-integration.

### 3. Domain — a pluggable dispatch table; net and fs are reference implementations

A Domain is the specialization an executor runs against a ring: which op-tags
it owns, what registry it carries, how work arrives, and how results leave.
The decisive shift from [`architecture.md`](./architecture.md): **the domain
boundary is a public extension point**, and net/fs are its first two
implementations, not its purpose.

Concretely, a Domain supplies (in prose-trait form):

```
trait Domain {
    type Registry;            // per-token state: Connection map, Request slab, ...
    type Config;              // domain-specific options

    fn op_range(&self) -> Range<u8>;                          // its slice of the op byte
    fn dispatch(&mut self, ctx, op: u8, token: u64,
                result: i32, flags: u32);                     // op-tag -> handler
    fn source(&mut self, ctx);                                // accept / handoff-in / command-channel
    fn emission(&mut self, ctx) -> &mut EmissionChannel;      // results out (see §4)
    fn maintain(&mut self, ctx);                              // idle sweeps, shutdown drain
}
```

The substrate owns `Ring`, `Executor`, `EmissionChannel`, the op-tag packing,
and the registry contract. Domains implement the trait. The opcode space
this opens up — all already in the crate ferrings depends on:

- **net** (reference): accept/recv/send, multi-ring handoff
  ([`multi-ring.md`](./multi-ring.md)).
- **fs** (reference): stat/open/close/read/write/unlink/link/rename/...,
  request/response and streaming ([`fs.md`](./fs.md)).
- **timers**: `Timeout` / `TimeoutRemove` — a high-resolution timer wheel on
  the ring, usable by every other domain.
- **signals**: `WaitId` — child-process reaping and signal delivery without
  the classic SIGCHLD race.
- **sync**: `FutexWait` / `FutexWake` — cross-thread synchronization, lock-
  free data structures, futex-backed Mutex for the executor's own internals.
- **epoll-bridge**: `EpollCtl` / `PollAdd` — pull legacy fd-based subsystems
  (third-party native addons, classic sockets) onto the ring so a single
  executor can multiplex io_uring work and legacy readiness.

Third-party domains are expressible by implementing the trait and claiming an
op-tag range. That is the difference between a faster fs/net library and an
io_uring SDK for Node.

### 4. The emission channel — one mechanism beneath three handle shapes

[`architecture.md`](./architecture.md) gives two sink shapes: fire-and-forget
and Promise. That covers accept/recv/unlink/stat. It does not cover
`createReadStream`. The fix is not a third sink with separate plumbing — it
is **one mechanism** that all three handle shapes ride.

The mechanism has three ingredients, all verified reachable:

- **Request-id correlation**. Every logical operation carries a `request_id`
  in the `user_data` token field (the 56-bit space is plentiful). The JS side
  holds a `Map<request_id, handle>`.
- **Linked SQE chains** (`Flags::IO_LINK`, `io-uring/src/squeue.rs:107`). The
  SQEs of a logical stream are chained so the kernel executes and completes
  them in order, giving ordered chunk delivery without a userspace reorder
  buffer.
- **Persistent request id across the chain**. Every completion of a stream
  carries the same `request_id`; the JS side accumulates chunks onto the
  handle keyed by that id, and the terminal completion (zero-byte read, EOS
  marker, or chain terminator) settles the handle.

Three JS handle shapes ride this one channel:

| Handle | Settles? | Examples |
|---|---|---|
| **Promise** (one-shot) | on first CQE | stat, open, close, unlink, mkdir |
| **ReadableStream** / async iterator (finite stream) | on terminal CQE | `createReadStream`, `createWriteStream`, a bounded read loop |
| **subscribe** / emitter (infinite stream) | on cancel/close | net connection recv, `fs.watch` |

Net's "fire-and-forget" is the *infinite-stream* shape — a connection is a
long-lived stream of recv completions that never settles, just emits until
closed. This dissolves the fire-and-forget-vs-Promise binary: there is one
emission channel, and the only difference between a `stat` and a connection
recv is the JS handle shape and whether there is a terminal settle.

This unification is what makes the streaming fs surface (`createReadStream`)
not a separate machine from the one-shot surface (`stat`). It is also what
makes zero-copy streaming possible: each chunk completion hands JS a `Buffer`
slice (see next section) over the same channel.

## Zero-copy to JS `Buffer` — the north star, made concrete

The copy at [`src/uring.rs:4883`](../src/uring.rs#L4883) (and its would-be fs
equivalent) is the architectural ceiling. Under try-big-things-first, the
buffer-pool and emission primitives are designed against the destination:

> **A JS `Buffer` backed directly by a provided-buffer-ring slot, recycled
> when JS releases it.**

Mechanism (all N-API-level capabilities):

1. The pbuf-ring region is already an mmap of fixed-size slots
   ([`src/uring.rs:1461`](../src/uring.rs#L1461)). A slot is identified by
   `(bgid, buf_id)`.
2. On a recv/read completion, instead of copying bytes out, hand JS an
   **external `ArrayBuffer`** (`napi_create_external_arraybuffer`) backed by
   the slot's pointer + length, with a **finalizer** that returns the slot to
   its ring (`recycle(bid)`).
3. `Buffer.from(arrayBuffer)` gives the user a `Buffer` view over that
   external backing store. No copy. The bytes the kernel DMA'd are the bytes
   JS sees.
4. The emission channel delivers these Buffers as stream chunks; the
   `request_id` correlation keeps them ordered.

The two real problems, named and designed for, not deferred:

- **GC timing vs recycle.** V8 may hold a Buffer past its usefulness; the
  finalizer recycles the slot whenever GC eventually runs. Mitigation: a
  **hybrid recycle** — eager-recycle on an explicit JS `done` signal (the
  cooperative path, used by stream consumers that process-then-release) and
  finalizer-recycle as the fallback for the forgetful path.
- **Bounded-slot starvation.** The pbuf-ring has `bufferCount` slots; a
  misbehaving consumer holding many Buffers starves the recv path. The answer
  is **slot-pressure backpressure**: the ring reports slot depth, the
  emission channel applies backpressure (pause accept / pause read) when slot
  pressure crosses a threshold, rather than copying to escape starvation.

This is the hardest part of the substrate. That is precisely why it is
architectural, not a phase-2 nicety, and why the buffer-pool and sink
primitives must be designed against it from the outset rather than retrofitted.

## Topology: how rings relate

Multi-ring composition lives in a topology layer, inheriting
[`multi-ring.md`](./multi-ring.md) but with the **aggressive forms first**:

- **Handoff** (`MsgRingSendFd`) — fd ownership transfer between rings. Two
  invariants hold regardless of mechanism: an fd is owned by exactly one
  ring at any instant, with the transfer as the atomic boundary; and the
  listener never closes a handed-off fd, the target never touches one it has
  not received. **Attempt `MsgRingSendFd` first** (kernel-mediated, no
  userspace queue, no eventfd); fall back to mpsc+eventfd only if it proves
  unworkable — do not build mpsc-first and entrench it.
- **Routing** — listener-bound (separate sockets per tier, near-free) as the
  starting point; source-addr/port rules; peek-then-handoff (needs
  `AsyncCancel`) deferred until a workload demands it.
- **Backpressure** — saturation policy per tier, **mandatory not optional**
  because a full handoff path is a *leaked fd*, not a dropped send.
  pause-accept (admin/high), shed-with-counter (bulk), degrade (probably not
  worth it).
- **Fixed-file tables** (`IORING_REGISTER_FILES` + `fixed_fd`) — the thing
  that makes handoff cheap by cutting per-op `fget`. Optional acceleration,
  but architecturally first-class.

Topology relates to domains by *not* being one: an fs ring is a non-listening
ring fed by the command channel, a peer in the executor's ring set but not a
routing participant ([`fs.md`](./fs.md) §relation-to-multi-ring).

## Node integration

The substrate engages the Node platform, not just NAPI:

- **`node:net` / `node:fs` drop-in as the surface north star.** `lib/fs-promises.js`
  is not an adapter — it is a polyfill for `node:fs/promises`, API-identical,
  so a consumer can swap `require('node:fs/promises')` for
  `require('ferrings/fs')` (or, ambition permitting, a loader hook /
  `--experimental-io-uring` flag wires it behind the built-in).
- **`worker_threads` as executors.** An executor may be a Node worker_thread;
  rings live on the worker and hand proxy handles back to the main thread.
  Registered buffers and fixed-file tables could be shared across worker
  boundaries. This is the natural home for the "executor" abstraction in
  Node's own concurrency model, and it is where the question "is an executor
  a worker_thread?" gets answered affirmatively.

## The layering (after the abstractions, because it serves them)

The layer cake, revised. The decisive difference from
[`architecture.md`](./architecture.md): **core and topology are one runtime
layer**, honestly. The prior doc's "core knows nothing about how many rings
exist" is over-reach — the whole point of the substrate is multi-ring
composition, and the resource managers (BGID, memlock, stats) live in core
precisely because there can be many rings. The defensible invariant is
**core is domain-blind and ring-flavor-agnostic**, not ring-count-blind.

```
┌──────────────────────────────────────────────────────────────────────┐
│ L5  JS facades     node:net · node:fs/promises polyfills · CLI          │
├──────────────────────────────────────────────────────────────────────┤
│ L4  napi/          FFI boundary: #[napi] objects, domain classes,        │
│                    external-ArrayBuffer Buffer bridge                    │
├──────────────────────────────┬────────────────────────────────────────┤
│ L3  domains (pluggable)      │   reference domains ship in-tree          │
│     net/  · fs/              │   timers/ · signals/ · sync/ · epoll/      │
│     (Domain trait impls)     │   (third-party domains: same trait)        │
├──────────────────────────────┴────────────────────────────────────────┤
│ L2  runtime/        Ring (flavor axis) · Executor (threads⇄rings) ·       │
│   (= core+topology)   EmissionChannel · op-tag packing · registry contract │
│                       buffer pools (pbuf-ring/fixed/zcrx) · BGID & memlock │
│                       allocators · stats · handoff · routing · backpressure│
├──────────────────────────────────────────────────────────────────────┤
│ L1  caps/·zcrx/     capability probing · ZCRX registration (over runtime)│
├──────────────────────────────────────────────────────────────────────┤
│ L0  kernel          io_uring (io-uring 0.7.12) · libc · Linux             │
└──────────────────────────────────────────────────────────────────────┘
```

Dependency rules, strict and enforced by visibility:

```
facades   →  napi
napi      →  domains  (+ runtime for primitives)
domains   →  runtime                       (siblings over runtime; never each other)
runtime   →  (kernel only)
caps/zcrx →  runtime
```

The load-bearing invariant, restated honestly:

> **`runtime` is domain-blind and ring-flavor-agnostic.** It compiles with
> no domain present. It is *not* ring-count-blind — it owns the ring set and
> the resource managers that exist because rings are plural. Domains never
> reference each other; adding a domain touches `domain/` + `napi/` + a
> facade, and nothing else.

The testable form: `runtime` and the domain trait compile and link with
*zero* domains present, against a synthetic no-op domain in tests. That is
the real keystone invariant, and it is preserved.

## Invariants (what must not regress)

Carried forward from [`architecture.md`](./architecture.md) and tightened:

- **Failure isolation.** A crashing bulk ring/executor must not take the
  admin tier or the fs ring with it. Isolation comes from ring/resource
  separation; the executor abstraction preserves and generalizes this.
- **The fast path stays fast.** The reorg must not regress the README
  benchmarks; the modern-flavor-default must not regress them either. The net
  hot path owes nothing to fs, timers, or topology at runtime.
- **Honest capability reporting.** Every opcode use is gated on a probe;
  every ring reports its flavor and feature set; fs declares io_uring-backed
  vs syscall-fallback ops; silent registration downgrades and memlock
  exhaustion are surfaced. The substrate tells the truth about what it is
  doing.
- **No copy at the JS boundary on the hot path.** The zero-copy north star is
  an invariant, not an aspiration — once landed, regressions to copy-based
  Buffer construction on recv/read are breaking changes.

## Roadmap under try-big-things-first

The sequencing rule:

> **Structural, reversible work may stage. Feature work leads with the
> aggressive form and treats the safe form as a contingency, not a default.
> A stage is wrong if it entrenches a design that must later be unwound.**

**Phase 0 — allocation discipline, in place.** Land the
[`alloc.md`](./alloc.md) wins (completion-drain `Vec` reuse,
`event_type`-as-discriminator) in today's `src/uring.rs`. Smallest diff;
protects the benchmark before any reorg; stops the architecture inheriting
N copies of the churn.

**Phase 1 — extract `runtime` core by code motion.** Pull ring, op-tag
packing, buffer pools, command channel, stats, and error out of `uring.rs`
as `pub(crate)` re-exports. No behavior change. (Maps to
[`structure.md`](./structure.md) §migration.)

**Phase 2 — extract the generic driver, keyed by flavor.** Refactor the six
`run_*_inner` bodies into a small **driver family keyed by ring flavor**
(modern / sqpoll / zcrx / blocking), parameterized by a domain dispatch
table. **Land modern-flavor (defer-taskrun + single-issuer) as the default
ring in this phase** — not deferred. This is the keystone, behavior-bearing
step; guard with the full transport suite and the README benchmark gate.

**Phase 3 — process-scoped resource managers + the Domain trait.** BGID
allocator (kills hardcoded 7), memlock accounting, per-ring/per-tier stats,
and **the public Domain trait** with net refactored to implement it. Ship the
trait even though only net uses it — that is the point.

**Phase 4 — zero-copy emission channel + Buffer.** Build the
external-ArrayBuffer-backed `Buffer` over pbuf-ring slots, the
request-id-correlated + `IO_LINK`-ordered emission channel, and the three JS
handle shapes (Promise / ReadableStream / subscribe). **Attempt stage 3
(pbuf-ring-region-backed Buffer) directly** with hybrid recycle and
slot-pressure backpressure. Fall back to registered-buffer-copy only on
demonstrated failure.

**Phase 5 — `fs` domain, streaming.** Add `fs/` (request registry, op
builders, statx→Stats, syscall-fallback) on the now-stable runtime. Use the
finite-stream handle for `createReadStream`/`createWriteStream` from day one
— not a retrofit. Aim `MsgRingSendFd`-shaped ordering where it applies.
Touches no `net/` file.

**Phase 6 — `topology` (multi-ring), aggressive handoff first.** Build
handoff via **`MsgRingSendFd` first**, listener-bound routing, per-tier
backpressure, and the listener/pool split ([`multi-ring.md`](./multi-ring.md)
Shape A). mpsc+eventfd handoff is the contingency, not the default. Rides on
the Phase 3 allocators.

**Phase 7 — `node:net` / `node:fs` drop-in + future domains.** Polyfill
facades; `worker_thread` executors; then timers/signals/sync/epoll-bridge as
new domains proving the extension point.

Phases 1–3 are reversible reorganization. Phases 4–7 are the audacious
surface, each leading with its aggressive form. The ordering front-loads
the substrate (1–4) so the features (5–7) are additive.

## Open questions, architecture-gating

Each is **attempted directly** and fallen-back-from only on demonstrated
failure, per the posture rule.

- **SQPOLL on the latency tier.** Attempt it directly on the admin ring; do
  not pre-measure-then-decide. The fallback is the modern flavor, which is
  already good.
- **External-ArrayBuffer `Buffer` over pbuf-ring slots.** Attempt stage 3
  directly. The hard parts (GC vs recycle, slot starvation) are design
  problems with named answers (hybrid recycle, slot-pressure backpressure).
- **`MsgRingSendFd` handoff.** Attempt it first, not mpsc-first.
- **`worker_thread` executors.** Attempt a worker_thread-backed executor as
  the Node-integration proof, not a side investigation.
- **One fs ring vs several; one executor per tier vs shared.** Resolve by
  attempting the lean topology (shared executor, several rings) first and
  splitting only on demonstrated contention.
- **Does priority need CPU scheduling on top of isolation?** Attempt
  ring+resource isolation alone first; layer `nice`/`SCHED_BATCH`/cgroups
  only if isolation proves insufficient under measurement.

## Relationship to the corpus

- This doc supersedes [`architecture.md`](./architecture.md) as the more
  aggressive apex. That doc remains a valid record of the "tidy refactor"
  position; [`arch-review.glm.md`](./arch-review.glm.md) records why this
  one reaches further.
- The reference docs ([`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md),
  [`alloc.md`](./alloc.md)) remain the fact-finding substrate; this doc
  consumes them and occasionally overrides their more cautious direction
  calls under try-big-things-first.
- [`structure.md`](./structure.md) needs revision against this layering (the
  `topology/`-vs-`core/` split collapses into `runtime/`; `domain/` replaces
  the fixed `net/`+`fs/` peers; the flavor axis and executor concept need
  module homes). That revision is a follow-up.

## Cross-references

- [`architecture.md`](./architecture.md) — the prior apex; the "tidy refactor"
  position this doc reaches past.
- [`arch-review.glm.md`](./arch-review.glm.md) — the critique that motivated
  this doc; the north stars and the try-big posture are stated there first.
- [`multi-ring.md`](./multi-ring.md) — topology, handoff, isolation; the
  reference for Phase 6.
- [`fs.md`](./fs.md) — fs domain, opcode coverage, Promise bridge; the
  reference for Phase 5.
- [`alloc.md`](./alloc.md) — allocation gaps; the reference for Phase 0.
- [`structure.md`](./structure.md) — concrete source tree (needs revision
  against this layering).
- [`README.md`](./README.md) — the one-line corpus index.
