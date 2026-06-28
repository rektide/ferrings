# ferrings: the io_uring runtime for Node — cross-synthesis

A cross-synthesis of the three bold apex candidates —
[`arch.opus.md`](./arch.opus.md), [`arch.glm.md`](./arch.glm.md), and
[`arch.gpt.md`](./arch.gpt.md) — grounded by the prior apex
([`architecture.md`](./architecture.md)), its review
([`arch-review.glm.md`](./arch-review.glm.md)), the reference docs
([`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md),
[`alloc.md`](./alloc.md)), and re-verified against the actual code and the
io-uring 0.7.12 / napi 3.9.4 crates. Everything in `.design/` is advisory, this
included. The code, the kernel, and measurements are the only authorities.

The three bold docs **converge** on a single architecture far more than they
diverge — that convergence is itself the strongest signal in the corpus and is
treated here as settled. This doc spends its length on the **three places they
each got something wrong or incomplete**, where a synthesis genuinely advances
past all of them, and on **adopting each one's best unique contribution**.

## Cross-comparison: where the candidates stand

All four apex docs (including the timid [`architecture.md`](./architecture.md))
agree on the spine: a domain-blind, **ring-count-aware** runtime; the
Runtime/Executor/Ring(flavor)/Domain/JS-handle decomposition; the
op-tag/token/registry triad as the universal correlation model; modern ring
flavor as default with ZCRX as vanguard not exception; one request-id-correlated
completion mechanism beneath three+ JS handle shapes; zero-copy to JS `Buffer`
as a constraint not an optimization; the whole opcode space in scope with the
domain boundary as a public extension point; Node-compatible surfaces;
try-big-things-first. That is the convergent architecture, and it is right.

Where they differ, and who is strongest:

| Dimension | [`arch.opus.md`](./arch.opus.md) | [`arch.glm.md`](./arch.glm.md) | [`arch.gpt.md`](./arch.gpt.md) | Synthesis takes |
|---|---|---|---|---|
| **Stream ingestion primitive** | `ReadMulti`/`RecvMulti` into pbuf (verified exists) — **correct** | unbounded `IO_LINK` chains — **wrong** (no flow control) | windowed `IO_LINK` chains — **partly right** | opus's multishot for ingestion; gpt's windows for *sequences* — they are two different jobs (Advance 1) |
| **Zero-copy buffer model** | external Buffer + copy-on-pressure hybrid; finalizer-thread hazard named | external Buffer; finalizer recycles slot **directly** — **a correctness bug** | **`BufferLease` + generation id**; slot-pressure policy table — **most concrete** | gpt's BufferLease+generation, fixed by opus's thread-affinity finding (Advance 2) |
| **Flavor↔executor coupling** | **fully derived** (single-issuer ⇒ many-rings-per-thread-never-reverse; poll strategy from flavor) | treats them as independent axes — **under-specified** | states the single-issuer rule correctly | opus's derivation, hardened into a placement rule (Advance 3) |
| **Cancellation** | **first-class** (`AsyncCancel` by request_id; cancel/complete race; multishot) | mentioned only for peek-routing | in invariants/registry, not designed | opus's, woven through generations + bus |
| **Structural placement of topology** | a runtime concern | a runtime layer | **routing in `domain/net`, handoff plumbing in runtime** — **most correct** | gpt's split |
| **Layering model** | layer cake | layer cake + testable no-op-domain invariant | **planes (domains plug sideways)** — **best mental model** | gpt's planes + glm's testable invariant |
| **Fallback rigor** | kill-criterion table | prose posture | **fallback-policy table + disaggregated copy counters** — **most operational** | gpt's tables + opus's kill-criteria |
| **Attack plan** | horizontal phases | horizontal phases | **vertical cuts** (prove whole stack on `createReadStream`) — **best for try-big** | gpt's vertical cuts, spine front-loaded |
| **Ring flavors** | 4 (blocking/sqpoll/defer/zcrx) | 4 | **5 (+iopoll for direct-I/O files)** | gpt's 5 |

Net: **gpt is the strongest single doc** — planes, BufferLease+generation, the
topology placement, the fallback rigor, the vertical-cut plan, and the invariant
set are all its. **opus contributes the three sharpest technical corrections**
(`ReadMulti`, the finalizer-thread hazard, the flavor↔executor derivation, and
cancellation). **glm contributes the cleanest layer invariant** (compiles+links
against a synthetic no-op domain) and the crispest flavor table. The synthesis
is gpt's frame, corrected and deepened by opus, with glm's testable invariant.

## The convergent architecture (settled; stated tightly)

Five independent axes the current code fuses into one worker body
([`src/uring.rs`](../src/uring.rs), 1 server → 1 thread → 1 ring →
[2354](../src/uring.rs#L2354), [3029](../src/uring.rs#L3029)):

1. **Runtime** — process-scoped owner of resource *ledgers* (BGID allocation vs
   hardcoded [`BGID = 7`](../src/uring.rs#L30); `RLIMIT_MEMLOCK` accounting
   across pbuf/fixed/ZCRX pools; op-tag range allocation; fixed-file policy;
   stats by runtime/executor/ring/domain; cached capability probes that report
   *active* behavior; shutdown ordering). Domain-blind, ring-count-aware.
2. **Executor** — drives ≥1 rings on ≥1 threads; the missing concept between
   "worker" and "ring." Decouples **isolation** (rings + budgets + registries)
   from **parallelism** (threads). See Advance 3 for the placement rule.
3. **Ring** — kernel `io_uring` + registered resources, with **flavor** as a
   first-class axis. Five flavors, all reachable in io-uring 0.7.12:

   | Flavor | Setup | Role |
   |---|---|---|
   | `compat` | `IoUring::new` | fallback when modern flags fail/disabled |
   | `taskrun` *(default)* | `single_issuer` + `defer_taskrun` (+`coop_taskrun`/`taskrun_flag`/`no_sqarray` where supported) | almost everything; ZCRX already ships 2 of 3 ([2153](../src/uring.rs#L2153)) |
   | `sqpoll` | `taskrun` + `setup_sqpoll(_cpu)` | latency tiers that can spend a kernel poll thread |
   | `zcrx` | `taskrun` + CQE32 + NIC RQ | hardware-bound receive |
   | `iopoll` | `setup_iopoll` | direct-I/O storage files (gpt's addition) |

   The driver becomes a **small family keyed by flavor**, not one blocking loop.
   "ZCRX is special" dissolves — it is the most aggressive flavor, and plain
   rings follow its lead.
4. **Domain** — a pluggable `Domain` (op-tag range + sources + registry + SQE
   builders + dispatch + maintain + shutdown). net and fs are the first two
   *reference* implementations; timers/poll/sync/process/device/copy are future
   domains (all opcodes verified present: `Timeout`/`TimeoutUpdate`, `PollAdd`/
   `EpollCtl`/`EpollWait`, `FutexWait/Wake/WaitV`, `WaitId`, `UringCmd16/80`,
   `Splice`). The boundary is a public extension point.
5. **JS handle** — how JavaScript *observes* a native request id; not the domain.
   Promise (one-shot terminal) / Readable·Writable·async-iterator (finite
   ordered) / EventEmitter·subscription (infinite until cancel) / diagnostics.

The honest seam, agreed by all three bold docs and stated best by gpt: the
runtime is **domain-blind** (it never knows TCP from fs from futex) but **not
ring-count-blind** (BGID, memlock, fixed files, stats, executor placement exist
*because* rings are plural). glm's testable form: runtime + the `Domain` trait
compile and link with **zero domains present**, against a synthetic no-op domain
in tests.

## Advance 1 — two streaming mechanisms, not one (resolving the IO_LINK muddle)

All three bold docs conflate two different jobs under "stream," and each picks a
different wrong-or-partial primitive: opus uses multishot for everything, glm
uses unbounded `IO_LINK` chains (which remove flow control and fail-the-rest the
whole stream on one error), gpt uses windowed chains (better, but still the wrong
tool for byte ingestion). The synthesis: **they are two mechanisms because they
are two jobs.**

- **Byte ingestion** (recv, file read — bytes flow *in* until EOF/close) →
  **a multishot op into the provided-buffer ring**: `RecvMulti` for net
  (already in use, [1461](../src/uring.rs#L1461)) and **`ReadMulti`** for fs
  (verified present in the crate; neither glm nor gpt used it). One SQE yields
  an ordered stream of completions, each handing back a buffer id; no userspace
  reorder buffer; **flow control is buffer availability** — stop re-providing
  slots when the JS consumer is behind, resume when leases return. This is the
  demand-driven stream. `IO_LINK` is the wrong tool: you cannot know a stream's
  length up front, and chain-fail-the-rest is not stream semantics.

- **Ordered op sequences** (do A then B then C with kernel-enforced order:
  write-then-`fsync`, write at an offset computed by a preceding op, a bounded
  read window) → **windowed `IO_LINK`** (gpt's insight, kept). Bounded chains
  whose in-order + fail-the-rest semantics *match* the operation; the window
  size is the backpressure unit. This is `copyFile` via `Splice`, durable write
  paths, and bounded read-ahead — not byte streams.

So `createReadStream` is multishot `ReadMulti` ingestion (Advance 2 makes each
chunk zero-copy); a durable `write({flush:true})` is a windowed write→fsync
link. Separating them kills the muddle that produced three different wrong
answers.

## Advance 2 — the BufferLease, with a generation guard and a recycle ring

gpt's **`BufferLease`** is the right zero-copy contract and the most concrete
proposal in the corpus:

```
BufferLease { ring_id, pool_id, slot_id, generation, len, buffer, release() }
```

`buffer` is an external JS `Buffer` backed *directly* by a pbuf/fixed/ZCRX slot
(napi `napi_create_external_arraybuffer` + finalizer; verified available under
napi8). No copy from NIC/disk to JS. gpt's **slot-pressure policy** turns
today's hidden copy ([1714](../src/uring.rs#L1714) → [4883](../src/uring.rs#L4883))
into a chosen policy: `pause` (stop arming recv/read) / `shed` (close+counter) /
`copy-on-pressure` (copy only past a threshold, counted) / `fail`, with
disaggregated counters (`leasedZeroCopyBytes`, `copiedBecausePressure`,
`copiedBecauseCompat`). Keep all of this.

But gpt and glm both miss the **correctness bug** opus caught, and the fix
*completes* gpt's design:

- **napi finalizers run on the JS thread.** glm says the finalizer "returns the
  slot to its ring `recycle(bid)`" directly — but under the `taskrun`/`zcrx`
  flavor the ring is **single-issuer**: only its owning executor thread may
  submit the re-provide SQE. A finalizer (JS thread) and `release()` (JS thread)
  therefore **cannot recycle directly**.
- **The fix:** `release()` and the finalizer both write `(pool_id, slot_id,
  generation)` to a per-ring **lock-free MPSC recycle ring**, which the owning
  executor drains each tick and re-provides. This is *separate* from the
  command channel ([4040](../src/uring.rs#L4040)) — recycle is higher-frequency,
  fixed-size, and allocation-free (just a slot id), so welding it onto the
  command path (opus's first instinct) would bottleneck the zero-copy hot path.
  A dedicated recycle ring is the resolution of opus's own open question.
- **The `generation` field (gpt) is what makes this safe.** Each slot carries a
  generation; a lease holds the generation it was issued at; the worker bumps
  the generation when a slot is force-reclaimed (shutdown, cancel, stream
  destroy). A stale finalizer that fires *after* reclaim writes an old
  generation, which the executor drops as a no-op. This is the guard against
  double-release and use-after-reclaim — the invariant gpt states ("a leased
  slot is either live in JS or available to the kernel, never both") made
  *mechanical*.

So the zero-copy path is: multishot completion → executor wraps the slot in an
external Buffer + BufferLease at the slot's current generation → JS consumes →
`release()`/finalizer enqueues `(slot, generation)` to the recycle ring →
executor validates generation and re-provides. Cooperative `release()` is the
fast path; the finalizer is the safety net; the generation makes both idempotent.

**Kill-criterion:** if, under the benchmark harness at target load, the
copy-on-pressure valve fires on a large fraction of completions — consumers hold
leases too long for the bounded slot count — zero-copy is net-negative and the
fallback (recycled-`Vec` freelist, [`alloc.md`](./alloc.md) Gap 3.2) becomes the
default *behind the same BufferLease interface*. Attempted directly; this retires
it.

## Advance 3 — executors place rings by compatible wait discipline

glm presents flavor and executor as independent axes ("decouples isolation from
parallelism"); gpt states the single-issuer rule correctly but still lets an
executor own an arbitrary ring set. opus derives the coupling. The synthesis
hardens it into a **placement rule**:

- **`defer_taskrun` requires `single_issuer`** (kernel-enforced). A single-issuer
  ring is submitted-to and reaped-by exactly **one** thread, ever. So one thread
  may own *many* single-issuer rings, but a ring may **never** be driven by two
  threads or migrate between them. "N rings on M threads" is only legal as
  *many-rings-per-thread*, never one-ring-per-many-threads.
- **An SQPOLL ring already has a thread** — the kernel poller. Its userspace side
  barely runs (write SQEs, reap CQEs, optional `IORING_ENTER_SQ_WAKEUP`). Near-
  zero userspace cost is exactly why it suits an *idle* latency tier, but it
  spends a kernel thread, so it does not scale to many tiers.
- **Therefore an executor's poll strategy is a function of its rings' flavors**,
  and the runtime must **place rings into executors by compatible wait
  discipline**, not arbitrarily: a `taskrun` ring and a `blocking` ring on one
  thread force the worse wait semantics on both, so the runtime groups them. The
  clean rule: *an executor owns rings of one wait-discipline class* (taskrun-
  enter, sqpoll-wake, or blocking-timeout); mixing requires a deliberate
  dominant-strategy choice, reported.

This makes the lean topology real **and** correct: admin/high/normal/bulk as
**four `taskrun` rings on one executor thread** (each its own budget, BGID,
registry — full *resource* isolation) instead of four idle threads each on a
100 ms timeout ([`multi-ring.md`](./multi-ring.md) §allocation-gaps).

The honest cost, which glm waves away: sharing a thread trades **failure**
isolation (a panic takes every ring on the thread), even as it preserves
*resource* isolation. So executor placement is an explicit per-tier knob —
`isolation: "thread"` (own executor; admin wants this) vs `isolation: "shared"`
(joins an executor; bulk tolerates it). The executor is precisely where a
deployment trades thread count against failure-blast-radius.

## Cancellation, woven through the lifecycle

A Node-faithful runtime must cancel (`AbortSignal` in `fs/promises`,
`stream.destroy()`, timeouts). glm and gpt both under-design this; opus makes it
first-class; the synthesis *composes* it with Advance 2's generations:

- A `request_id` **is** the cancellation handle. `cancel(request_id)` submits
  `AsyncCancel` (verified present) against the in-flight SQE found via the
  domain registry, **bumps the generation** of any leases the request holds (so
  late completions/finalizers no-op), and settles the JS handle as aborted.
- The **cancel/complete race** is handled by the registry tracking
  "cancel-requested"; whichever of the cancel-CQE or the op-CQE lands first wins,
  the other is dropped by generation/state check. This is exactly the
  "registry entry dropped exactly once" invariant (gpt) made operational —
  completion, cancel, shutdown, and JS-handle-abandonment converge on one
  cleanup path.
- **Timeouts** are a `Timeout` op linked to the request (`IO_LINK`), giving
  deadline semantics for any domain for free — the timer domain serving the
  others, as gpt's future-domains table anticipates.

Cancellation, BufferLease generations, and exactly-once registry cleanup are one
lifecycle, not three features. Designing them together on day one is the
canonical case for try-big: retrofitting cancellation into a registry that
assumed one-shot completion is precisely the unwind the posture exists to avoid.

## Adopted from the field, with attribution

These need no improvement; the synthesis takes them as-is:

- **Planes, not layers** (gpt). Domains plug *sideways* into the runtime; only JS
  surfaces sit *above* it. A layer cake mis-models the domain relationship.
- **Topology placement** (gpt). Handoff *plumbing* (`MsgRingSendFd`, fixed-file
  install) is a runtime service; routing *policy* (listener-bound / source-addr
  / peek-then-`AsyncCancel`) is `domain/net` behavior. Resource accounting and
  ring placement are runtime because all domains use them.
- **Transparent acceleration with uniform fallback** (opus framing + gpt rigor).
  The surface is API-identical to `node:net`/`node:fs`; each op is
  io_uring-accelerated where an opcode wins and falls back to syscall/libuv where
  none exists ([`fs.md`](./fs.md): chmod/chown/utimes/readdir/realpath have no
  opcode), with the capability surface reporting which path ran. gpt's discipline
  binds: **silent fallback is a bug**; fatal fallback is a user-selected policy;
  every downgrade (compat ring, copy lease, raw fd, syscall, mpsc handoff) is
  counted. gpt's **conformance harness** (run Node-builtin scenarios against
  ferrings surfaces) is the drop-in proof; **no silent monkey-patching of
  builtins** — an opt-in, loud loader hook only.
- **The completion bus record** (gpt): `Completion { runtime_id, ring_id,
  domain_id, request_id, sequence, op, result, flags, payload }`, batched to JS,
  keyed by `request_id` on the JS side. Replaces the ad-hoc `TcpEvent` +
  `event_type` string ([`alloc.md`](./alloc.md) Gap 2).
- **The testable domain-blindness invariant** (glm): runtime links against a
  synthetic no-op domain with zero real domains compiled in.

## The unifying mechanism, assembled

The three native→JS edges all ride one bus, distinguished only by JS handle and
whether there is a terminal settle, and the recycle/cancel lifecycle hangs off
it:

```
ingestion (RecvMulti/ReadMulti) ─┐
ordered seq (windowed IO_LINK)  ─┼─► Completion{request_id, seq, op, result, flags, lease?}
one-shot op                     ─┘            │
                                              ▼
                            CompletionBus ──► TSFN batch ──► JS handle map{request_id}
                                              │                  ├ Promise (settle on terminal)
                                  BufferLease(slot, generation)  ├ Readable/Writable (finite)
                                              │                  └ subscribe (infinite)
                          release()/finalizer (JS thread)        cancel(request_id)
                                              │                  │  AsyncCancel + gen-bump
                                              ▼                  ▼
                            per-ring lock-free RECYCLE RING ◄─ generation guard
                                              │ (drained by owning executor each tick)
                                              ▼
                                   re-provide slot to pbuf-ring
```

Backpressure is one vocabulary at every bounded edge (gpt's invariant): pbuf
slots (Advance 2 policies), SQ/CQ depth, the command channel, the recycle ring,
the handoff channel (a full one is a *leaked fd*, never a silent drop,
[`multi-ring.md`](./multi-ring.md) §handoff-backpressure), and JS stream demand —
each with named `pause`/`shed`/`copy`/`fail` behavior, each reported.

## Source shape (delta to structure.md)

Adopt gpt's tree (planes → `runtime/` + `domain/` + `napi/`), with the recycle
ring and cancellation made explicit, and `iopoll` in the flavor module:

```
src/
  napi/        runtime.rs · net.rs · fs.rs · completion.rs · buffer.rs(BufferLease+finalizer)
               · options.rs · info.rs · caps.rs
  runtime/     op.rs(tag alloc, packing, request ids) · ring.rs · flavor.rs(compat/taskrun/
               sqpoll/zcrx/iopoll) · executor.rs(placement by wait-discipline) ·
               driver.rs(family keyed by flavor) · ledger.rs(BGID/memlock/fixed-files) ·
               completion.rs(bus + batching) · command.rs(JS→worker) · recycle.rs(NEW:
               per-ring lock-free slot-return ring) · cancel.rs(NEW: AsyncCancel by
               request_id, gen-bump, cancel/complete race) · stats.rs · caps.rs ·
               buffers/{provided,fixed,zcrx,lease}.rs
  domain/      mod.rs(Domain trait) · net/{listener,pool,connection,handoff,routing,
               backpressure}.rs · fs/{request,builders,stream,stat,fallback}.rs ·
               timer/ poll/ sync/ process/   (future, trait-constrained)
  zcrx/        abi.rs · probe.rs
```

`handoff.rs`/`routing.rs` live in `domain/net` (socket-domain behavior); the
runtime offers only the handoff *primitive* (`MsgRingSendFd` + fixed-file
install). JS facades become transparent-acceleration backends holding the
`Map<request_id, handle>` and the `release()`/finalizer signals.

## Attack plan — vertical cuts, spine first

gpt's vertical cuts over horizontal phases: each cut proves the *whole stack* on
one path, so no safe intermediate API becomes load-bearing. Front-load the spine.

0. **Allocation discipline + BGID allocator, in place** (all docs agree;
   preconditions, entrench nothing): [`alloc.md`](./alloc.md) Gap 1/2 +
   retire `BGID = 7` in today's `uring.rs`.
1. **Runtime spine with `taskrun` default.** Build `runtime::{ring,flavor,op,
   ledger,stats,driver}` beside `uring.rs`; attempt `taskrun` first, fall back to
   `compat` *through capability reporting*. Hoist completion scratch reuse here.
2. **Current TCP as a `Domain`, public API unchanged.** Port net onto
   `Domain` + the completion bus; `createTcpServer` and the README benchmark
   must not move. The compat facade may still emit `eventType` strings; the
   native bus must not. Proves the trait on a real domain (glm's keystone).
3. **BufferLease spike on recv** — pbuf-slot external Buffers, `release()` +
   finalizer + the recycle ring + generation guard + slot-pressure policy. The
   hardest, highest-leverage cut; everything streaming rides it.
4. **`MsgRingSendFd` handoff spike** with fixed-file tables, behind a `Handoff`
   trait; mpsc+eventfd is the contingency *behind the same trait*, counted.
5. **fs stream before fs breadth.** Prove `stat`/`open`/**`createReadStream`
   (`ReadMulti` + BufferLease)**/`write`/`close` through the request slab and the
   bus. If the architecture cannot host `createReadStream` cleanly, it is the
   wrong architecture for Node — so prove it early, not last.
6. **Node-shaped surfaces + conformance harness** — `ferrings/fs/promises`,
   `ferrings/fs`, `ferrings/net` over the same domains; tests against Node
   builtins; opt-in loud loader, no monkey-patching.
7. **Executor multiplexing** — drive several idle tiered rings from one executor
   (Advance 3), proving isolation ≠ idle-thread-count; keep dedicated executors
   as the `isolation: "thread"` choice.

Every cut leads with its aggressive form and pre-commits the kill-criterion;
the fallback lives behind the same interface and reports itself.

## Invariants (gpt's set, hardened)

- **A ring owns its registered resources.** pbuf/fixed/ZCRX/fixed-file slots do
  not cross rings without an explicit runtime transfer protocol.
- **An fd has exactly one closing owner.** Handoff has one atomic ownership
  boundary; source never closes after transfer, target never uses before receipt.
- **A registry entry is dropped exactly once.** Completion, cancel, shutdown, and
  JS-handle-abandonment converge on one cleanup path (made operational by
  generations + the cancel/complete race resolution above).
- **A leased slot is live-in-JS XOR available-to-kernel, never both** —
  enforced by the generation guard on the recycle ring.
- **No silent slot starvation.** The zero-copy path may never deadlock ingestion
  for want of buffers; copy-on-pressure and slot-pressure backpressure are not
  optional — they are the price of attempting zero-copy.
- **The fast path does not branch on inactive domains.** A net-only runtime runs
  no fs/timer/plugin check per packet; the flavor default must not regress the
  README benchmark.
- **Backpressure is explicit at every bounded edge**, each with named policy.
- **Capability reports describe *active* behavior**, not just kernel support;
  every fallback is counted and visible to the operator, invisible to the caller.
- **The runtime compiles and links without any built-in domain** (glm's testable
  domain-blindness, against a synthetic no-op domain).
- **Failure isolation is an explicit executor knob**, not a free property of
  thread-per-ring.

## Open questions that survive the synthesis

Cross-comparison resolved the mechanism disputes (streaming, buffers, executor
placement). What remains genuinely open and architecture-gating:

- **Does `taskrun` default match-or-beat the blocking driver on *this* workload?**
  ferrings' published numbers come from the blocking loop; single-issuer+defer is
  best-practice in general but must be proven on the existing fast path — the one
  bet that could undermine the shipping product, so measured first.
- **Is the dedicated recycle ring fast enough, or does it need to fuse with the
  CQ drain?** A per-ring MPSC drained each tick is the proposal; if it adds a
  tick of latency to recycle under load, the re-provide may need to happen
  inline in the completion drain rather than via a separate structure.
- **Mixed-flavor executors: group internally, or forbid?** Advance 3 says place
  by wait-discipline class; whether one executor may hold multiple classes (with
  a dominant strategy) or must own exactly one class is unresolved.
- **Does `worker_thread`-backed execution respect single-issuer cleanly?** An
  executor *may* be a worker_thread (all three docs); whether registered buffers
  and fixed-file tables can be shared across the worker boundary without
  violating single-issuer is a real kernel/napi question, attempted as the
  Node-integration proof, not assumed.
- **Does priority need CPU scheduling atop ring isolation?** Attempt
  ring+budget+executor isolation alone first; layer `nice`/`SCHED_BATCH`/cgroups
  only on measured insufficiency.

## Relationship to the corpus

This doc is the **convergent position** across the three bold apexes: it
supersedes none of them as a record (each holds a unique contribution credited
above) but is the synthesis to build from. [`arch.gpt.md`](./arch.gpt.md) is its
closest single source; [`arch.opus.md`](./arch.opus.md) supplies the three
technical corrections; [`arch.glm.md`](./arch.glm.md) the testable invariant;
[`architecture.md`](./architecture.md) the original bones and the timid baseline
the bold docs reached past. [`structure.md`](./structure.md) needs revision
against the planes model (`topology/` collapses into `runtime/` + `domain/net`;
the recycle and cancel modules are new). The reference docs
([`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md), [`alloc.md`](./alloc.md))
remain the fact-finding substrate. All advisory; the code and the kernel decide.
