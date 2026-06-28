# architecture.md — review and bolder reframing

A critique of [`architecture.md`](./architecture.md) as a *next-generation
substrate* rather than as a refactor. The bones of that doc are right — the
Ring/Worker/Domain split, the op-tag/token/registry triad, the source/sink
edge abstraction are the correct unifying concepts and this review builds on
them, not against them. But the doc delivers the *skeleton* of a substrate
while stopping short of the reach that would make ferrings the io_uring
runtime for Node rather than a tidier version of what exists.

### Posture: ambition as a value, "try big things first"

This review is shaped by an explicit principle that should govern the whole
corpus and the roadmap that follows it:

> **Attempt the end state directly. Accept the risk of a too-big bite over
> the risk of building something safe but mildly wrong and then having to
> wrestle the architecture forward out of a mis-design. A failed bold
> attempt that we learn from is cheaper than an entrenched timid one we have
> to unwind.**

Where [`architecture.md`](./architecture.md) phases toward correctness —
"land the safe version first, defer the aggressive one until measured" — this
review argues the opposite posture: **land the aggressive one, and fall back
only if it proves unworkable.** The phased approach optimizes for "always
shippable." The try-big approach optimizes for "arrives at the right
destination." For a speculative next-gen architecture, the second is the
right optimization. The roadmap section near the end restates this as a
concrete planning rule.

This is not a license for recklessness; the invariants in
[`architecture.md`](./architecture.md) §invariants-to-preserve (failure
isolation, fast path stays fast, honest capability reporting) still bind. It
is a bias for the destination over the staging.

## The reframe: refactor vs next-gen

[`architecture.md`](./architecture.md) says it inverts the reference-doc
ratio — "they're 75 % fact-finding, this commits to decisions." But it
commits at the wrong altitude. It commits to a *six-layer split* before
reckoning with the things that actually determine whether ferrings is a
runtime or a library: the driver model (SQPOLL / defer-taskrun), the JS copy
boundary, stream-native sinks, the full opcode space, and Node-platform
integration.

The layering is fine. What's missing is a set of **performance and reach
north stars stated up front**, to which any layering is answerable. Right now
the layers are answerable only to "core is domain-blind," which is a
structural invariant, not a performance or reach goal. The north stars below
are the things the architecture should commit to *before* it commits to a
directory layout.

## North stars the layering must serve

Stated here so the rest of the review, and the eventual v2 of
[`architecture.md`](./architecture.md), can be measured against them.

1. **Zero-copy from NIC/disk to JS `Buffer`.** The copy at
   [`src/uring.rs:4883`](../src/uring.rs#L4883) (and its would-be fs
   equivalent) is the architectural ceiling, not an optimization footnote.
2. **SQPOLL / defer-taskrun / single-issuer as the default ring flavor**,
   not an exception. Latency tiers (admin) want SQPOLL; everything wants
   defer-taskrun.
3. **Isolation decoupled from threads.** N rings on M threads must be
   expressible, so priority isolation is not bought with idle threads.
4. **Stream-native sinks.** `createReadStream`/`createWriteStream`/connection
   recv are streams, and the sink shape must be designed for them from day
   one — not retrofitted onto a Promise-or-event-callback binary.
5. **`node:net` / `node:fs` drop-in as the surface north star.** The
   substrate aims to be the io_uring *implementation* of Node's built-in I/O,
   not an alternative API.
6. **The whole opcode space is in scope.** net and fs are the first two
   domains; timers, signals, sync, and an epoll-bridge are future domains on
   the same substrate, and the domain boundary is a public extension point.

Every critique below is one of these six, wearing detail.

## 1. The driver model is the biggest miss — and ZCRX is the vanguard

[`architecture.md`](./architecture.md):99–105 builds the whole architecture
around the *blocking* driver: `submit → wait_for_completions → drain →
dispatch → re-submit`. That is the 2019 io_uring model. The performance
present — on kernels ferrings already targets — is the opposite:

- **`IORING_SETUP_SQPOLL`** has the kernel poll the SQ in its own thread;
  userspace never submits-and-waits, it just pushes SQEs and they go. This is
  the single biggest latency win io_uring offers, and it is exactly right for
  the "admin tier needs sub-microsecond wakeups" case
  ([`multi-ring.md`](./multi-ring.md) §scenarios) that the priority-tier
  pitch depends on. The architecture never names SQPOLL as a target.
- **`IORING_SETUP_DEFER_TASKRUN` + `SINGLE_ISSUER`** moves completion
  processing into the submitting task's context instead of softirq. This is
  the modern best practice — and ferrings *already uses it*, but only on the
  ZCRX ring ([`src/uring.rs:2153`](../src/uring.rs#L2153)).

This inverts the way [`architecture.md`](./architecture.md) treats ZCRX. The
doc frames ZCRX as the divergent exception that resists driver unification.
**ZCRX is the vanguard.** Plain rings should follow it: single-issuer +
defer-taskrun should be the *default* ring flavor, the legacy blocking/plain
ring the exception for configs that cannot. A next-gen architecture leads
with "every ring is the modern flavor unless it cannot be," and the
much-debated driver unification falls out of that rather than fighting it.

**Reframe.** Make ring *flavor* (blocking / SQPOLL / defer-taskrun+single-
issuer / ZCRX) a first-class axis of `core/ring.rs`, and let the driver shape
follow from flavor. Then "ZCRX is special" dissolves — it is one flavor among
four, the most aggressive one — and the driver becomes a small family keyed
by flavor, not one loop straining to absorb a divergent path.

## 2. Threads: an executor decouples isolation from parallelism

The Ring/Worker/Domain abstraction hard-codes "worker = one ring on one
thread" ([`architecture.md`](./architecture.md):99). For the priority-tier
use case at the heart of [`multi-ring.md`](./multi-ring.md) — admin/high/
normal/bulk — that model is wasteful: four threads, each idling on its own
100 ms timeout, each pinning its own memlock budget, for tiers that are
mostly idle.

io_uring was designed to break the libuv assumption that one loop owns one
thread. **One thread can drive many rings** (poll them together, or
coordinate via `IORING_MSG_RING`). The lean topology for priority isolation is
one thread with N rings, not N threads with one ring each. The doc's
`topology/` layer is built on the assumption that rings = threads = failure
domains. But failure isolation comes from *separate rings with separate
budgets*, not necessarily from separate threads.

**Reframe.** Introduce an **executor** concept between worker and ring. An
executor owns ≥1 threads and drives ≥1 rings. Isolation is a property of
ring/resource separation; parallelism is a property of executor sizing.
These are two axes the current design collapses into one, and collapsing
them forecloses the most attractive deployment topology for the exact use
case the multi-ring work exists to serve.

## 3. The JS copy boundary — aim at the end state directly

The copy is documented in [`alloc.md`](./alloc.md) Gap 3 as a "research
item." It belongs in the architecture doc as a north star, because it shapes
the entire buffer-pool and sink design. The three plausible stages:

1. Registered-buffer recv (kernel pins pages once) — still copies to a
   JS-owned `Vec`/`Buffer`.
2. `External`-`ArrayBuffer`-backed `Buffer` with finalizer-driven recycle —
   JS `Buffer` points at pool memory, recycle on GC.
3. Full provided-buffer-ring-region-backed `Buffer` — JS `Buffer` points
   directly into the mmap'd pbuf-ring region, recycle the slot on finalizer.

[`architecture.md`](./architecture.md), by silence, defaults to stage 1 and
defers stage 3. Under the try-big-things-first posture, **aim at stage 3
directly.** Stages 1 and 2 entrench a copy-based architecture that then has
to be unwound; stage 3 is the destination, and the risk (GC timing vs slot
recycle; JS holding many Buffers starving the bounded pbuf-ring slot count)
is a design problem to solve, not a reason to stage.

**Reframe.** State "zero-copy to JS `Buffer`" as a north star. Design the
buffer-pool and sink primitives against stage 3 from the outset: a `Buffer`
backed by a pbuf-ring slot, with a hybrid recycle strategy (eager-recycle on
an explicit JS `done` signal for the cooperative path; finalizer-recycle as
the fallback for the forgetful path). The bounded-slot-starvation risk is
real and named — solve it with slot-pressure backpressure rather than by
copying. Accept that this is the hardest part of the substrate; that is
precisely why it is architectural and not a phase-2 nicety.

## 4. Sinks: three shapes, one mechanism — promise + linked chains + persistent request id

[`architecture.md`](./architecture.md):144–147 gives two sink shapes:
fire-and-forget (net events) and Promise (one-shot fs). That covers
accept/recv/unlink/stat. **It does not cover `createReadStream`**, which is
neither — it is a stream.

But — and this is the constructive unification — the stream sink does not
need a separate machine. It can ride the same mechanism as the Promise sink,
extended:

- **Promise bridge**: each request carries a `request_id`; JS holds a
  `Map<request_id, handle>`; completions carry the id in `user_data`'s token
  field ([`fs.md`](./fs.md) §per-request-correlation).
- **Linked io_uring chains** (`IOSQE_IO_LINK`): chain the SQEs of a logical
  read so they execute and complete in order, giving ordered chunk delivery
  without a userspace reorder buffer.
- **Persistent request id across the chain**: every completion of the stream
  carries the same `request_id`; the JS side accumulates chunks onto the
  handle keyed by that id, and the terminal completion (zero-byte read or an
  EOS marker) settles the stream / resolves the backing Promise.

Under this view, the three sink shapes are really three **JS handle shapes**
riding one mechanism:

| Sink | JS handle | Completes? | Examples |
|---|---|---|---|
| one-shot | `Promise` | yes, on first CQE | stat, open, close, unlink, mkdir |
| finite stream | `ReadableStream` / async iterator | yes, on terminal CQE | `createReadStream`, `createWriteStream`, a finite `read` loop |
| infinite stream | subscribe / event emitter | no, until cancelled/closed | net connection recv, `watch` |

All three run on request-id correlation + linked-chain ordering. The
difference is only the JS-side handle and whether there is a terminal settle.
Net's fire-and-forget is the *infinite stream* shape — a connection is a
long-lived stream of recv completions that never "completes," just emits
until closed. That is a stronger unification than "three sink shapes with
separate plumbing": **one mechanism, three handle specializations.**

**Reframe.** Generalize the promise bridge into a **request-id-correlated,
link-ordered emission channel**. The sink abstraction becomes "how does JS
want to observe this request-id's completion stream" — Promise for
one-shot, ReadableStream for finite, emitter for infinite — rather than three
unrelated edges. This also dissolves the awkward "fire-and-forget vs Promise"
binary in [`architecture.md`](./architecture.md) §sources-and-sinks and
makes the fs and net sinks the same primitive with different JS wrapping.

## 5. Domains: net and fs are reference implementations, not the substrate

The doc names net and fs as the two domains and hardcodes them as the
built-in peers over core. But the io_uring opcode space is huge and the
abstraction already supports all of it. The crate ferrings depends on exposes
`Timeout`/`TimeoutRemove` (timers), `WaitId` (signals, child processes),
`FutexWait`/`FutexWake` (cross-thread sync, lock-free structures), `EpollCtl`
(bridge legacy fd-based systems onto the ring), `PollAdd` (generic fd
readiness). All are "dispatch table + registry + source/sink."

**Reframe.** Pitch ferrings as **the io_uring runtime for Node**, with
domain-pluggability as a first-class architectural commitment:

- net and fs are **reference implementations** of the domain trait, not the
  substrate's purpose.
- timers, signals, sync, and an epoll-bridge are future domains on the same
  substrate, with the same isolation, pooling, and stats.
- The domain boundary is a **public extension point** (a trait: dispatch
  table + registry + source/sink + op-tag range), so third parties can add
  domains — an io_uring SDK for Node, not a faster fs/net library.

This is the single most important reframe for "carrying us far into the
future." It is the difference between a library and a runtime, and the bones
in [`architecture.md`](./architecture.md) already support it — they just stop
short of claiming it.

## 6. Node integration is absent

The doc stops at "napi objects + JS facades." A next-gen design engages with
the Node platform directly.

- **Drop-in for `node:net` / `node:fs`** as the surface north star. The
  substrate aims to *be* the io_uring implementation behind
  `require('node:fs/promises')` — loader hook, `--experimental-io-uring`, or
  at minimum an API-identical swap. [`structure.md`](./structure.md) sketches
  `lib/fs-promises.js` as "an adapter"; reframe it as a polyfill for
  `node:fs/promises`.
- **`worker_threads`.** Rings could live on a worker_thread and hand a proxy
  to the main thread, or be transferable/listable across workers; registered
  buffers and file tables could be shared across worker boundaries. The
  architecture is silent on the Node threading model, treating "main thread +
  native Rust workers" as the only option. Given the executor concept above,
  this is the natural place to ask whether an executor *is* a worker_thread.

## 7. The honesty fix: core + topology are one runtime layer

[`architecture.md`](./architecture.md):79 makes "core knows nothing about
how many rings exist" the load-bearing invariant. But the *whole point* of
the substrate is multi-ring composition, and the resource managers have to
live in `core` (because pools need them) while being *about* the ring set
(which is topology). The doc splits this awkwardly: BGID/memlock in core,
ring_set in topology, with core pretending not to know about the thing
topology is composing. The purity is aspirational and slightly dishonest
about where the seams actually are.

**Reframe.** Soften the claim to what is actually defensible: **core is
domain-blind and ring-flavor-agnostic.** It is *not* ring-count-blind — it
owns the resource managers that exist precisely because there can be many
rings. Admit that core + topology are one runtime layer that owns the ring
set, the resource managers, and the driver. The domain-blindness invariant
(the load-bearing one, the testable one — "compiles without net or fs") is
preserved; the ring-count-blindness invariant is dropped as over-reach.

## The bolder architecture in one paragraph

ferrings is the **io_uring runtime for Node**: a multi-ring, multi-domain
substrate where rings are first-class resources with an explicit flavor axis
(blocking / SQPOLL / defer-taskrun+single-issuer / ZCRX), driven by executors
that decouple isolation from parallelism (N rings on M threads), exposing
domains (net, fs, and later timers, signals, sync, epoll-bridge) as pluggable
dispatch tables over a unified opcode/token/registry core with a single
request-id-correlated, link-ordered emission channel beneath three JS handle
shapes (Promise / ReadableStream / subscribe), zero-copy to JS `Buffer` as
the buffer-pool north star, and packaged as a drop-in backend for `node:net`
and `node:fs`. [`architecture.md`](./architecture.md) delivers the *skeleton*
of this — the Ring/Worker/Domain and op-tag/registry abstractions are the
right bones — and stops short of every piece of the reach.

## The attack-plan principle, as a planning rule

Restate try-big-things-first as a concrete rule for sequencing work:

> **For each north star, attempt the most aggressive viable form first. Fall
> back to a less aggressive form only if the attempt demonstrably fails —
> not because the aggressive form is unproven. A phased plan that stages
> toward correctness must justify each stage against "does this stage entrench
> a design we will have to unwind?" If it does, the stage is wrong even if it
> ships sooner.**

Applied to the open questions in [`architecture.md`](./architecture.md)
§open-questions, this means: attempt SQPOLL on the latency tier directly
rather than "measure whether SQPOLL helps"; attempt the pbuf-ring-region-
backed `Buffer` directly rather than stage through registered-buffer-copy;
attempt `MsgRingSendFd` handoff directly rather than mpsc-first. Each may
fail, and falling back is fine; what is not fine is building the safe
version, declaring victory, and never reaching the destination because the
safe version is now load-bearing.

The roadmap in [`architecture.md`](./architecture.md) should be rewritten
under this rule. Phases 1–3 (the reorg) can stay phased because they are
structural and reversible. Phases 4–5 (fs, topology) should lead with the
aggressive forms and treat the safe forms as contingencies, not defaults.

## Concrete edits to architecture.md

1. **Add a "North stars" section above the layering**, containing the six
   above. Make the layers answerable to them, not the reverse.
2. **Reframe ZCRX as vanguard, not exception.** Ring flavor becomes a
   first-class axis (blocking / SQPOLL / defer-taskrun+single-issuer / ZCRX);
   target defer-taskrun+single-issuer as the default. Driver shape follows
   flavor.
3. **Introduce `executor` between worker and ring** so "N rings on M threads"
   is expressible. Make isolation (rings + budgets) and parallelism
   (executors) two axes.
4. **Elevate zero-copy to JS `Buffer` to a north star** and design
   buffer-pool + sink against the pbuf-ring-region-backed stage directly,
   with slot-pressure backpressure as the answer to bounded-slot starvation.
5. **Generalize the promise bridge into a request-id-correlated, link-ordered
   emission channel** beneath three JS handle shapes (one-shot / finite
   stream / infinite stream). Drop the "fire-and-forget vs Promise" binary.
6. **Pitch the whole opcode space as in-scope and make the domain boundary a
   public extension point.** net and fs are reference domains.
7. **Name `node:net` / `node:fs` drop-in as the surface north star**, not an
   adapter footnote. Engage `worker_threads` as a real option.
8. **Soften "core is ring-count-blind" to "core is domain-blind and
   ring-flavor-agnostic."** Admit core+topology are one runtime layer.
9. **Add an "Attack-plan principle" section** that restates try-big-things-
   first as the sequencing rule for the roadmap, and rewrite Phases 4–5 to
   lead with the aggressive forms.
10. **Add SQPOLL, zero-copy-to-`Buffer`, `MsgRingSendFd`-direct, and the
    unified sink mechanism to the open-questions list as
    architecture-gating**, with the posture that each is attempted directly
    and fallen-back-from only on demonstrated failure.

## What to keep (the bones are right)

So this review does not read as pure demolition:

- **Ring/Worker/Domain** is the correct first abstraction. The critique is
  that worker is over-bound to one ring+one thread (executor splits that),
  not that the split is wrong.
- **The op-tag/token/registry triad** is exactly right and is what makes
  domain-pluggability and the unified sink mechanism possible. This review
  *extends* it (request-id correlation across link chains) rather than
  replacing it.
- **The cross-cutting resource managers** diagnosis (BGID, memlock, file
  tables, stats) is correct; the critique is only that they expose core's
  unavoidable ring-set awareness, which should be admitted.
- **The phased-reorg sequencing for the structural work** (Phases 1–3) is
  sound, because that work is reversible.
- **The invariants-to-preserve** (failure isolation, fast path, honest caps)
  still bind and are correctly stated.

The doc is a strong foundation that stops one level short of its own
ambition. The bolder architecture above is the destination those bones
point at; the job is to claim it explicitly rather than approach it
sideways through safe stages.
