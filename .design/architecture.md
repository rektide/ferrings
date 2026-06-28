# ferrings architecture: a multi-ring io_uring system for Node.js

This is the apex document of the `.design/` corpus. It synthesizes the three
exploratory docs — [`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md), and
[`alloc.md`](./alloc.md) — and the earlier module sketch in
[`structure.md`](./structure.md) into one coherent architecture, and states the
shape the codebase should grow into. Where those docs are 75 % reference and
25 % direction, this one is the opposite: it commits to a layering and names the
abstractions, so the reference docs become the *why* behind each decision here.

[`structure.md`](./structure.md) is the companion to this document: it carries
the concrete source tree and per-module responsibilities. This document carries
the reasoning, the unifying abstractions, and the roadmap.

## The mandate has changed

ferrings began as a focused, well-targeted thing: a Linux `io_uring` TCP/HTTP
transport for Node, one server to one thread to one ring. That focus is a
strength and the fast path it produced is real (see the README benchmarks). The
new mandate is broader by design:

> **ferrings is a comprehensive, well-structured, multi-ring `io_uring` system
> for Node.js — a substrate on which multiple isolated rings serve multiple
> domains (sockets today, filesystem next, more later), composed for
> management, priority, and failure isolation rather than merely for scale.**

Three forces drive the expansion, each documented in its own reference doc:

- **Multi-ring topology** ([`multi-ring.md`](./multi-ring.md)): rings as
  first-class, isolated resources — admin vs data plane, priority tiers,
  bulk-traffic absorption — with connection handoff between them.
- **A filesystem domain** ([`fs.md`](./fs.md)): a `fs/promises`-shaped surface
  backed by `io_uring` file opcodes, request/response rather than streaming.
- **Allocation discipline** ([`alloc.md`](./alloc.md)): the per-tick and
  per-event allocations that are tolerable on one ring and compound on N.

The problem is that today *all three* land on one 6700-line `src/uring.rs` where
server, ring, thread, transport, and dispatch are fused into a single concept.
You cannot add a second ring, a second domain, or a shared resource allocator
without threading it through code that assumes it is the only ring serving the
only transport. The architecture below unfuses those concepts so the three
forces become additive features instead of rewrites.

## The synthesis in one picture

The whole system collapses into six layers with a strict one-way dependency
flow. Each layer is a directory under `src/` (detailed in
[`structure.md`](./structure.md)).

```
┌──────────────────────────────────────────────────────────────────────┐
│ JS facades        index.js · lib/tcp-transport.js · lib/fs-promises.js │  L5
│                   bin/ferrings.js (CLI)                                 │
├──────────────────────────────────────────────────────────────────────┤
│ napi/             FFI boundary: #[napi] objects + server/fs classes     │  L4
├───────────────────────────────┬──────────────────────────────────────┤
│ net/  (socket domain)         │  fs/  (filesystem domain)              │  L3
│   listener · pool · http·echo │    request registry · op builders      │
│   connection state · emitter  │    promise bridge · statx→Stats        │
├───────────────────────────────┴──────────────────────────────────────┤
│ topology/         ring set · handoff · routing · backpressure ·         │  L2
│                   fixed-file tables  (how rings relate)                  │
├──────────────────────────────────────────────────────────────────────┤
│ core/             ring lifecycle · generic worker driver · op-tag space  │  L1
│   buffers/        · command channel · buffer pools · BGID allocator ·    │
│   caps/ zcrx/       memlock budget · stats primitives · capabilities     │
├──────────────────────────────────────────────────────────────────────┤
│ kernel            io_uring (io-uring 0.7.12) · libc · Linux              │  L0
└──────────────────────────────────────────────────────────────────────┘

dependency direction is strictly downward:
  napi → {net, fs, caps, zcrx}
  net  → topology → core
  fs   → core                       (fs joins topology only as a non-listening ring)
  caps → core ;  zcrx → core
  core → (kernel only)
```

The load-bearing claim of this architecture: **`core` knows nothing about
sockets, files, promises, NAPI, or how many rings exist.** Everything specific —
a connection, a path string, a Promise resolver, a priority tier — lives above
it. That is what lets net and fs be peers, and what lets one ring or fifty share
the same engine.

## Three unifying abstractions

The three reference docs describe three different-looking problems. They are the
same three problems wearing different clothes. Naming the shared abstractions is
the actual synthesis.

### 1. Ring, Worker, Domain — three things today fused into one

Today "server = ring = thread = transport." Split it into three independent
concepts:

- **Ring** — a kernel `io_uring` plus its registered resources (SQ/CQ, buffer
  pools, BGID, fixed-file table). A passive resource with a config. Built plain
  or ZCRX-flavored (`core/ring.rs`). Multiple coexist.
- **Worker** — the generic driver loop that owns one ring on one thread:
  `submit → wait_for_completions → drain CQEs → dispatch by op-tag → run
  maintenance → re-submit`, plus eventfd command wakeup and shutdown drain. This
  loop is identical across HTTP, TCP, echo, and the future fs worker; today it
  is hand-copied six times (`run_*_inner`, [multi-ring.md](./multi-ring.md)
  §worker-lifecycle). It belongs in `core/driver.rs`, parameterized by a
  **dispatch table** the domain supplies.
- **Domain** — the specialization a worker runs: which op-tags it handles, what
  state registry it owns, what work-source feeds it, and what result-sink it
  settles. `net` and `fs` are domains. A domain is *not* a ring and *not* a
  thread; it is the behavior plugged into the driver.

This one split simultaneously solves the multi-ring duplication (one driver, N
rings) and admits fs (a new domain on the same driver) and shrinks the six
worker bodies toward one. It is the keystone refactor.

### 2. The op-tag / token / registry triad

Every CQE carries exactly one correlation word: `user_data`, packed today as
`(op_u8 << 56) | token_u56` ([fs.md](./fs.md) §user_data-packing). Generalize
the two halves:

- **Op class** (top byte) names *what kind of completion this is*. Today five
  net tags (`OP_ACCEPT/RECV/SEND/PROVIDE/COMMAND`). Add an fs block
  (`OP_STATX/OPENAT/READ/WRITE/...`, starting at 16 per [fs.md](./fs.md)
  §regardless-of-shape) and a control block (`OP_HANDOFF` for `MsgRing`
  completions). One closed enum, three ranges.
- **Token** (low 56 bits) names *which instance*. It is an fd, a connection id,
  or a request id — and which one it is, is implied by the op class.
- **Registry** turns a token back into per-op state. Net owns a connection map
  keyed by fd/conn-id (`TcpWorkerState`); fs owns a request slab keyed by
  request id ([fs.md](./fs.md) §per-request-correlation); handoff carries a
  conn-id across rings. **Same scheme, one registry per domain.**

This is why fs's "I need per-request correlation" and multi-ring's "I need to
tag a handed-off fd" and net's existing connection map are not three mechanisms
— they are one mechanism (`core/op.rs` defines the packing; each domain owns its
registry). The registry is load-bearing for correctness: a dropped CQE leaks an
entry, so cleanup-on-completion and cleanup-on-shutdown are part of the contract.

### 3. Work-sources and result-sinks as the domain's two edges

A domain is fully described by its two edges plus its dispatch table and
registry:

| Edge | Net listener | Net pool | fs worker | HTTP/echo |
|---|---|---|---|---|
| **Source** (work in) | `accept_multi` | handoff-in + JS commands | JS commands only | `accept_multi` |
| **Sink** (results out) | (routes) | `TcpEventEmitter` (fire-and-forget) | promise bridge (per-request settle) | none / native |

- **Sources**: accept (listener rings), handoff-in (pool rings receiving an fd
  via `MsgRingSendFd` or mpsc), and the command channel (every ring, via eventfd
  + `OP_COMMAND`). All three already exist or are sketched; `core/command.rs`
  owns the generic command-channel+eventfd plumbing that today is TCP-specific
  (`enqueue_command`, `drain_tcp_commands`).
- **Sinks**: the *fire-and-forget* event emitter (net — JS gets an event,
  settles nothing) and the *per-request* promise bridge (fs — each completion
  resolves one Promise via a JS-side deferred map; [fs.md](./fs.md) §Decision-2
  picks TSFN+deferred-map over `AsyncTask` to avoid threadpool blocking). Both
  are `ThreadsafeFunction` wrappers; the difference is whether the JS side
  settles a Promise.

Framed this way, `net-listener`, `net-pool`, `fs-worker`, and `http-worker` are
four instantiations of one shape: *(source set, dispatch table, registry,
sink)*. That uniformity is the architecture's payoff.

## Cross-cutting resource managers (process-scoped, not ring-scoped)

The multi-ring doc's sharpest findings are all the same kind of bug: a resource
that is *implicitly per-ring* and breaks the moment a second ring exists. The
fix is to make each one an **explicit process-level allocator** that rings draw
from. These live in `core` and are shared by every ring:

- **BGID allocator** (`core/buffers/bgid.rs`). Today `BGID = 7` is hardcoded
  ([multi-ring.md](./multi-ring.md) §BGID-is-hardcoded); buffer-group ids are
  per-ring and collide the instant two rings coexist. Replace the constant with
  an allocator that hands each ring a distinct BGID. **This is the cheapest
  unblock for any second ring and should be first.**
- **Memlock budget** (`core/buffers/memlock.rs`). Each ring pins
  `bufferCount×bufferSize` (+ send pool, + ZCRX area) against `RLIMIT_MEMLOCK`;
  ~5 default rings exhaust the README's 8 MiB ([multi-ring.md](./multi-ring.md)
  §locked-memory). Today a tier silently starves another. Make the budget an
  explicit accounted resource so over-subscription is a clear startup error, not
  a runtime surprise, and so it is reportable.
- **Fixed-file tables** (`topology/fixed_files.rs`). `IORING_REGISTER_FILES` +
  `fixed_fd` cuts the per-op `fget` on handed-off connections
  ([multi-ring.md](./multi-ring.md) §register-files). Optional accel, but
  exactly the thing that makes handoff cheap.
- **Stats aggregation** (`core/stats.rs` + `topology/ring_set.rs`).
  `TransportStats` is already `Arc`'d and folded into `ServerInfo`
  ([multi-ring.md](./multi-ring.md) §composable-stats). Generalize to per-ring /
  per-tier counters that aggregate into a topology-wide view (listener + each
  pool + each fs ring), so "bulk saturated, admin idle" and fs op-rates are both
  visible. fs adds a new counter family (ops submitted/completed, fallback
  syscalls, batch sizes, registry depth).

The through-line: anything the single-ring design got away with by hardcoding or
implicit-per-ring (BGID, memlock, stats, file tables) becomes a named allocator
in `core` that the topology layer composes.

## Handoff, routing, backpressure: the topology layer

Layer L2 (`topology/`) is net-new and exists only because rings now relate to
each other. It is the home of the [`multi-ring.md`](./multi-ring.md) machinery:

- **Handoff** (`topology/handoff.rs`) — fd ownership transfer with two
  invariants that hold regardless of mechanism: (a) an fd is owned by exactly
  one ring at any instant, with the transfer as the single atomic boundary; (b)
  the listener never closes a handed-off fd and the target never touches an fd
  it has not received ([multi-ring.md](./multi-ring.md) §handoff-flow). Two
  implementations behind one interface: `MsgRingSendFd` (kernel-mediated, the
  destination) and `TcpCommand::Handoff` over mpsc+eventfd (reuses today's
  plumbing, the lower-risk first cut).
- **Routing** (`topology/routing.rs`) — the decision point, in increasing cost:
  listener-bound (separate sockets per tier, the near-free starting point) →
  source-addr/port rules → peek-then-handoff (needs `AsyncCancel`, defer until a
  workload demands it). ([multi-ring.md](./multi-ring.md) §routing-decision.)
- **Backpressure** (`topology/backpressure.rs`) — saturation policy per tier:
  pause-accept (admin/high), shed-with-counter (bulk), degrade (probably not
  worth it). A full handoff channel is a *leaked fd*, not a dropped send, so the
  policy is mandatory, not optional ([multi-ring.md](./multi-ring.md)
  §handoff-backpressure).

`fs` touches this layer only lightly: an fs ring is a non-listening ring that
takes work from a command channel, never from handoff
([fs.md](./fs.md) §relation-to-multi-ring). It is a peer of the priority pools
but not a routing participant.

## Allocation discipline is a precondition, not a phase-2 nicety

[`alloc.md`](./alloc.md) reads like an optimization backlog, but in the
multi-ring world it is a *precondition*: the per-tick completion-drain `Vec` and
the per-event `event_type` `String` cost ~nothing on one ring and multiply by N
across rings, each idling on its own 100 ms timeout
([multi-ring.md](./multi-ring.md) §allocation-gaps-compound;
[fs.md](./fs.md) §allocation-pressure). And fs makes it worse: TCP allocations
scale with connection count (bounded), fs allocations scale with request rate
(unbounded — per-request `CString`, per-request `statx`, per-request registry
entry).

So the roadmap front-loads the alloc fixes: close the completion-drain reuse and
the event-discriminator churn in the single-ring engine *before* scaling ring
count or adding the fs request slab, so the slab and the per-ring driver inherit
clean allocation behavior instead of N copies of the current churn.

## How each reference doc maps onto the architecture

A reader can navigate the corpus by layer:

| Reference doc | Primarily informs | Key artifacts it lands as |
|---|---|---|
| [`alloc.md`](./alloc.md) | `core/driver.rs`, `core/buffers/` | completion-drain reuse; event-discriminator as enum not `String`; request-slab reuse |
| [`multi-ring.md`](./multi-ring.md) | `topology/`, `core/buffers/{bgid,memlock}.rs`, `core/stats.rs` | handoff, routing, backpressure, BGID allocator, memlock budget, per-tier stats |
| [`fs.md`](./fs.md) | `fs/`, `core/op.rs`, `napi/fs.rs`, `lib/fs-promises.js` | request registry, op builders, promise bridge, statx→Stats, fallback syscalls |
| [`structure.md`](./structure.md) | the whole tree | per-module responsibilities and the migration sequencing |

## Roadmap

Phased so that every phase compiles and keeps `npm test` green, and so each
phase de-risks the next. Phases 0–3 are pure reorganization and primitives with
no user-visible feature; the audacious surface (multi-ring, fs) rides on top.

**Phase 0 — alloc discipline on the single ring.** Land the
[`alloc.md`](./alloc.md) fixes (completion-drain reuse, event-type
discriminator) in today's `uring.rs` before any move. Smallest diff, measurable
on existing benchmarks, and it stops the architecture from inheriting N copies
of the churn.

**Phase 1 — carve `core` / `caps` / `zcrx` by code motion.** Move the
runtime-agnostic engine (ring, op-tag packing, buffer pools, command channel,
stats, error) and the cohesive caps/zcrx blocks out of `uring.rs` as
`pub(crate)` re-exports. No behavior change. ([structure.md](./structure.md)
§migration.)

**Phase 2 — carve `net`, extract the generic driver.** Move sockets, connection
state, emitter, and the HTTP/TCP/echo bodies into `net/`; then refactor the six
worker bodies into one `core/driver.rs` parameterized by a net dispatch table.
This is the keystone refactor and the only behavior-bearing one in the
reorganization; guard it with the full transport suite.

**Phase 3 — process-scoped resource managers.** Replace hardcoded `BGID = 7`
with the allocator; add memlock accounting; generalize stats to per-ring. These
unblock *any* second ring and are independently valuable. Ship them even before
multi-ring features exist ("one tier" = today's single server).

**Phase 4 — `fs` domain.** Add `fs/` (request registry, op builders, promise
bridge, statx→Stats, inline fallback), `napi/fs.rs`, and `lib/fs-promises.js` on
top of the now-stable `core`. New code; touches no transport file. Start with
stat/open/close/read/write/unlink; defer registered read/write buffers and the
fallback spill-thread until measured. ([fs.md](./fs.md) §ways-forward.)

**Phase 5 — `topology` (multi-ring).** Build handoff (mpsc first, then
`MsgRingSendFd`), listener-bound routing, and per-tier backpressure. Introduce
the listener/pool split (Shape A in [multi-ring.md](./multi-ring.md)) for
priority tiers; keep independent-servers (Shape C) as the answer for pure domain
isolation. This is the most complex correctness work (fd ownership) and rides on
the resource managers from Phase 3.

The ordering is deliberate: the unglamorous middle (Phases 1–3) is what converts
"two monoliths" into a substrate, and both audacious features (Phases 4–5) then
become additive rather than invasive.

## Invariants to preserve

The expansion must not lose what the focused version got right:

- **Per-ring failure isolation.** The 1:1:1 model gives it for free
  ([multi-ring.md](./multi-ring.md) §failure-isolation). The driver/topology
  split must keep a crashing bulk worker from taking the admin tier or the fs
  ring with it. Shared dispatchers or shared pools that erode this are
  anti-goals.
- **The fast path stays fast.** Phase 0 protects it before reorg; Phase 2's
  driver extraction must not regress the README benchmarks. The net hot path
  owes nothing to fs or topology at runtime.
- **Honest capability reporting.** fs must declare which ops are io_uring-backed
  vs syscall-fallback ([fs.md](./fs.md) §fallback-ops); multi-ring must surface
  silent registration downgrades and memlock exhaustion
  ([multi-ring.md](./multi-ring.md) §probe-failure). The substrate tells the
  truth about what it is actually doing.

## Open questions, consolidated

The reference docs each carry a "things to measure" list; the ones that gate
*architecture* decisions (not just tuning) are:

- **`MsgRingSendFd` vs mpsc+eventfd** for handoff cost — decides whether
  `topology/handoff.rs` keeps both paths or collapses to one
  ([multi-ring.md](./multi-ring.md) §open-questions).
- **TSFN+deferred-map vs `AsyncTask`** for the fs promise bridge — [fs.md](./fs.md)
  argues TSFN on threadpool-blocking grounds; confirm before locking the JS
  surface ([fs.md](./fs.md) §Decision-2).
- **Does ring/pool/thread isolation alone make "bulk yields to admin" real, or
  is CPU scheduling (`nice`/`SCHED_BATCH`/cgroups) needed on top** — decides
  whether priority is purely an isolation feature or also a scheduling one
  ([multi-ring.md](./multi-ring.md) §open-questions).
- **One fs ring vs several** for typical Node fs loads — decides whether fs needs
  its own intra-domain fan-out or stays a single non-listening ring
  ([fs.md](./fs.md) §open-questions).

## Reading order

For someone new to the corpus: this document → [`structure.md`](./structure.md)
for the tree → the reference doc for whichever subsystem they are touching
([`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md), or
[`alloc.md`](./alloc.md)). See [`README.md`](./README.md) for the one-line index.
