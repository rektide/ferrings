# Multi-ring ferrings: reference, scenarios, and direction exploration

This document is the working touchstone for re-engineering ferrings from a
single-ring-per-server transport into a topology where multiple io_uring
instances coexist for **management, domain, and priority isolation** — not
merely for horizontal scaling.

It is intentionally long and mostly reference. The intended ratio is roughly
**75–85 % fact-finding and possibility-identifying** (what ferrings does today,
what the kernel offers, what each mechanism is for) and **15–25 % direction
shaping** (possible paths forward, sketched shapes, things to measure). None
of the direction is binding. It is offered as forward-thinking exploration.

Use it as the canonical background when discussing multi-ring work, the
configuration surface around rings and registered buffers, and the
handoff/ownership semantics that priority routing depends on.

File references are to `src/uring.rs` unless another path is given.

## How ferrings uses rings today

### Topology: 1 server → 1 thread → 1 ring

The current model is strictly one-to-one-to-one. Every running server
constructs exactly one io_uring, owned by exactly one worker thread:

- `start_server` (HTTP) [src/uring.rs:2327](../src/uring.rs#L2327),
  `start_tcp_echo_server` [src/uring.rs:2467](../src/uring.rs#L2467), and
  `start_tcp_server` [src/uring.rs:2607](../src/uring.rs#L2607) each spawn
  exactly one thread via `thread::Builder::new().name("ferrings-io-uring")`
  at [src/uring.rs:2354](../src/uring.rs#L2354),
  [2494](../src/uring.rs#L2494), [2639](../src/uring.rs#L2639).
- That thread runs one `run_*` → one `run_*_inner`, which constructs exactly
  one ring: `IoUring::new(config.queue_depth)` at
  [src/uring.rs:3029](../src/uring.rs#L3029) /
  [3412](../src/uring.rs#L3412) / [3823](../src/uring.rs#L3823), or
  `build_zcrx_ring(config.queue_depth)` at
  [src/uring.rs:2835](../src/uring.rs#L2835) /
  [3208](../src/uring.rs#L3208) / [3590](../src/uring.rs#L3590).
- Nothing is shared between servers. There is no ring pool, no
  multi-ring-per-server, and no second listen socket per ring.

The four other ring constructions
([src/uring.rs:2019](../src/uring.rs#L2019),
[2088](../src/uring.rs#L2088),
[2161](../src/uring.rs#L2161),
[2167](../src/uring.rs#L2167)) are **transient probe rings**, created and
destroyed inside `capabilities()` / `zcrx_probe()` to test kernel support.
They do not count toward the running topology.

So: **N running servers = N threads = N io_urings**, each fully independent.

### Worker lifecycle

Each `start_*` performs the same sequence
([src/uring.rs:2327–2400](../src/uring.rs#L2327)):

1. `bind_tcp_listener` → one listen socket, `listen_fd`.
2. `eventfd(0, EFD_CLOEXEC)` → one command-wakeup fd, `command_event_fd`.
3. `thread::Builder::new().spawn(...)` → the worker thread.
4. The worker, inside `run_*_inner`:
   - builds the ring (`IoUring::new` or `build_zcrx_ring`);
   - `register_probe` + capability checks
     ([src/uring.rs:3031–3049](../src/uring.rs#L3031));
   - sets up the buffer pool (`BufferPool::setup`,
     [src/uring.rs:3050](../src/uring.rs#L3050)) and optional fixed send pool
     (`setup_fixed_send_pool`, [src/uring.rs:2274](../src/uring.rs#L2274));
   - primes a multishot accept and a command-read on the eventfd;
   - signals readiness back to the caller via a oneshot channel
     (`WorkerReady`, [src/uring.rs:1046](../src/uring.rs#L1046));
   - enters the main loop: `wait_for_completions` → drain CQEs → dispatch on
     `user_data` → `ring.submit()`.

### Dispatch model

`user_data` is packed as `(op_u8 << 56) | token_u56`
([src/uring.rs:6191–6205](../src/uring.rs#L6191)). The op tag is one of
`OP_ACCEPT`, `OP_RECV`, `OP_SEND`, `OP_PROVIDE`, `OP_COMMAND`
([src/uring.rs:31–35](../src/uring.rs#L31)); the token is an fd or a
connection id. Connections themselves are tracked as raw `RawFd` plus a u32
`connection_id` ([src/uring.rs:1063](../src/uring.rs#L1063)), with an
`id_to_fd` map for id→fd lookup. **All io_uring ops use `types::Fd(fd)`.** This
fd-centricity is load-bearing for everything that follows.

## The ring and buffer mechanisms in play today

This section is reference: what each mechanism is, what it is for, and how it
behaves. The configuration table later in the document cites back to these.

### The worker ring itself (SQ/CQ)

The io_uring submission/completion queue pair that drives a worker. Built one
of two ways:

- **Plain worker ring**: `IoUring::new(queue_depth)` — default setup flags,
  regular 32-byte CQEs. Used for the non-ZCRX HTTP/TCP/echo workers
  ([src/uring.rs:3029](../src/uring.rs#L3029),
  [3412](../src/uring.rs#L3412),
  [3823](../src/uring.rs#L3823)).
- **ZCRX worker ring**: `IoUring::builder()` with
  `setup_single_issuer()` + `setup_defer_taskrun()` + 64-byte CQEs
  (`cqueue::Entry32`), in `build_zcrx_ring`
  ([src/uring.rs:2153–2158](../src/uring.rs#L2153)). Single-issuer and
  deferred-taskrun are required by the ZCRX path.

No variant uses `IORING_SETUP_SQPOLL`, `IORING_SETUP_COOP_TASKRUN`,
`IORING_SETUP_ATTACH_WQ`, `IORING_SETUP_CLAMP`, or `IORING_SETUP_NO_SQARRAY`
today. The main loop drives submission via
`wait_for_completions` → `submit_with_args` with a 100 ms `Timespec`
([src/uring.rs:6171](../src/uring.rs#L6171)), falling through on `ETIME`.

Its job: hold the SQ depth (`queueDepth`, default 64, clamped to a minimum of
8, [src/uring.rs:557](../src/uring.rs#L557) /
[727](../src/uring.rs#L727)) and the CQ (size left to the io-uring crate
default, which is 2× the SQ depth unless overridden).

### Provided buffer ring (receive) — `IORING_REGISTER_PBUF_RING`

This **is** the receive path. There is no toggle to disable it. Always set up
by `BufferPool::setup` ([src/uring.rs:1681](../src/uring.rs#L1681)); if the
kernel rejects the buffer ring, it silently falls back to legacy
`IORING_REGISTER_BUFFERS` + `PROVIDE_BUFFERS` via `LegacyProvidedBuffers`
([src/uring.rs:1605](../src/uring.rs#L1605),
[1690](../src/uring.rs#L1690)).

Mechanism: a ring of fixed-size buffers is mmap'd once at setup and registered
with the kernel. Each multishot-recv completion hands back a buffer id
(`cqueue::buffer_select(flags)`); after the bytes are consumed the slot is
returned with `recycle(bid)` ([src/uring.rs:1764](../src/uring.rs#L1764)) and
the kernel reuses it for the next recv. No per-recv heap allocation for the
slot itself — the bytes live in pre-registered pages.

Two knobs: `bufferCount` (entries, must be a power of two, ≤ 32 768) and
`bufferSize` (slot size, ≥ 512). The buffer-group id (`BGID`) is hardcoded to
`7` ([src/uring.rs:30](../src/uring.rs#L30)). `useRecvBundle` only changes how
multiple slots get consumed per event (concatenated into one Vec), not
registration.

### Registered send buffers — `IORING_REGISTER_BUFFERS` (`FixedSendBufferPool`)

TCP only. A contiguous `Vec<u8>` carved into `sendBufferCount` slots of
`sendBufferSize`, registered via `register_buffers`
([src/uring.rs:1412](../src/uring.rs#L1412)). A freelist hands slots out per
send ([src/uring.rs:1421](../src/uring.rs#L1421)) and reclaims them on
completion. Slots are selected per-SQE via `sqe.buf_index` plus the
`RECVSEND_FIXED_BUF` ioprio bit (`set_send_fixed_buffer`,
[src/uring.rs:5190](../src/uring.rs#L5190)).

Gated by `useRegisteredSendBuffer` (default `false`), and probed at startup
(`probe_registered_send_buffer`, [src/uring.rs:2166](../src/uring.rs#L2166)).
The HTTP server registers a single buffer holding the response body via
`setup_response_send_buffer` ([src/uring.rs:2302](../src/uring.rs#L2302)) — no
count or size knobs there; derived from `responseBody`.

What it buys: `SEND_ZC` against a registered buffer skips per-op page-pinning
(`get_user_pages`), which is the real per-op cost for zero-copy send. It does
**not** avoid the JS-boundary copy into the pool slot — see the subtleties.

### ZCRX (zero-copy receive) — separate registered area + RQ

Gated heavily (`useZeroCopyReceive`, mutually exclusive with `useRecvBundle`,
[src/uring.rs:715](../src/uring.rs#L715)). Requires a single-issuer +
deferred-taskrun + CQE32 ring, NIC header/data split, flow steering / RSS
isolation, and permissions. Its own `ZcrxRegistration`
([src/uring.rs:215](../src/uring.rs#L215)) manages a registered area and
receive queue, sized via `zcrxRxBufferSize`. Routing via `zcrxInterfaceName`
and `zcrxRxQueue`.

This is a fundamentally different receive model from the provided-buffer ring:
packets land in a DMA region shared with the NIC rather than in pbuf-ring
slots. It is the hardest mechanism to put behind a priority router because it
is bound to physical NIC queues.

### Probe rings (transient)

Four call sites create short-lived rings to test kernel support and return
capabilities to the caller: `probe_capabilities` (`IoUring::new(1)`),
`probe_zcrx_cqe32_ring` (`build_zcrx_ring(8)`),
`probe_registered_send_buffer` (`IoUring::new(8)`), and
`active_zcrx_registration_probe` (`build_zcrx_ring(8)`). Each is created,
queried, and dropped when the probe function returns. They are invoked on
demand by `capabilities()` / `zcrx_probe()` and are not part of the running
topology.

## The configuration surface today, and where it points

The table below is the unified view of every ring- and buffer-related knob
ferrings exposes today, plus two non-binding suggestion columns. The first
column names the mechanism so the table can be read as a tour of the whole
ring/buffer surface. Defaults and validation reflect what ferrings does now.

| Mechanism / ring | Knob | Default | Validation / bounds | Subtlety in current behavior | Suggested change (general) | Suggested change (multi-ring) |
|---|---|---|---|---|---|---|
| Worker SQ/CQ ring | `queueDepth` | 64 (min 8) | `unwrap_or(64).max(8)` ([557](../src/uring.rs#L557), [727](../src/uring.rs#L727)) | SQ depth only; CQ defaults to 2× SQ via the io-uring crate; no CQ knob | Expose CQ size; expose SQ size independently of SQ depth | Per-tier `queueDepth`; listener ring can be tiny (just accepts); bulk tier may want large depth |
| Worker SQ/CQ ring | ring setup flags | plain: defaults; zcrx: `single_issuer` + `defer_taskrun` + CQE32 ([2153](../src/uring.rs#L2153)) | not configurable | No `SQPOLL`, no `COOP_TASKRUN`, no `ATTACH_WQ` anywhere | Expose setup-flag choices; measure SQPOLL/COOP_TASKRUN tradeoffs | Flags may differ per tier (e.g., bulk on SQPOLL, admin on plain); `COOP_TASKRUN` attractive for latency tiers |
| Worker SQ/CQ ring | `BGID` | `7` | hardcoded ([30](../src/uring.rs#L30)) | Shared by all pbuf-ring usage on the ring; invisible to users | Auto-allocate distinct BGIDs | **Each ring must have a distinct BGID** — hardcoded `7` breaks the moment a second ring exists |
| Provided buffer ring (recv) | `bufferCount` | 512 | power of two, ≤ 32 768 ([520](../src/uring.rs#L520)) | Recv *requires* this; no disable toggle; legacy `PROVIDE_BUFFERS` fallback is silent ([1690](../src/uring.rs#L1690)) | Make the legacy fallback observable; allow explicit legacy-only | Per-tier sizing; bulk fewer/smaller, admin more; aggregate memlock accounting across tiers |
| Provided buffer ring (recv) | `bufferSize` | 2048 | ≥ 512 ([531](../src/uring.rs#L531)) | Slot size; recv-bundle concatenates multiple slots into one outgoing Vec per event | — | Per-tier (bulk larger for throughput, admin smaller for latency) |
| Registered send buffers | `useRegisteredSendBuffer` | `false` | opt-in toggle ([576](../src/uring.rs#L576), [749](../src/uring.rs#L749)) | Probe failure is **fatal** when opted-in ([2282](../src/uring.rs#L2282)); **silent downgrade** otherwise | Surface the silent-downgrade case; make probe outcome observable pre-start | Per-tier toggle; admin tier may insist on it, bulk may not |
| Registered send buffers | `sendBufferCount` | 256 | 1–65 535, TCP only ([665](../src/uring.rs#L665)) | Pool is **also auto-built when `useZeroCopySend` is on**, even if this flag is off ([2278](../src/uring.rs#L2278)) | Decouple "pool built" from "use registered send buffer" flag | Per-tier pools; ring-local, never cross-tier on handoff |
| Registered send buffers | `sendBufferSize` | 2048 | ≥ 64, TCP only ([674](../src/uring.rs#L674)) | Payloads larger than `slot_size` always go heap (`TcpSendData::Heap`) | — | Per-tier; size to expected payload profile of the tier |
| ZCRX | `useZeroCopyReceive` | `false` | mutually exclusive with `useRecvBundle` ([715](../src/uring.rs#L715)) | Needs NIC + kernel + queue setup + permissions; CQE32/single-issuer ring | Keep the gating; keep the probe surface | Hardware-bound; hardest tier to multiplex; needs distinct RX queues / flow-steering per ZCRX ring |
| ZCRX | `zcrxRxBufferSize` | 0 (probe default) | validated ([762](../src/uring.rs#L762)) | — | — | Per-NIC-queue |
| ZCRX | `zcrxInterfaceName` | unset | — | Selects the NIC for the area | — | Each ZCRX ring tied to one interface/queue pair |
| ZCRX | `zcrxRxQueue` | unset | — | Selects the RX queue | — | Distinct queue per ring; requires RSS/flow-steering setup |
| HTTP response registration | (none) | single buffer | derived from `responseBody`, no knob ([2302](../src/uring.rs#L2302)) | One registered buffer holds the fixed response; count/size not user-tunable | — | Not relevant to priority-routing TCP use case |
| Probe rings (transient) | (none) | — | created+dropped per `capabilities()` call | Four transient rings per capability probe ([2019](../src/uring.rs#L2019), [2088](../src/uring.rs#L2088), [2161](../src/uring.rs#L2161), [2167](../src/uring.rs#L2167)) | Cache probe results across calls | Per-tier probing only if features differ (unlikely) |
| Inter-ring handoff / routing | (none today) | — | no inter-ring handoff exists | No listener→pool routing, no `MsgRing` use, no priority routing | — | Net-new: `MsgRingSendFd` vs mpsc; backpressure; ownership; per-tier stats |

## Subtleties worth carrying forward

The table cells are terse by necessity; the behaviors below are the
non-obvious ones that any multi-ring work must respect. Several of them
interact with the multi-ring case in ways the single-ring design never had to
consider.

### Locked memory is the real multiplier per ring

Each running server pins locked memory (`RLIMIT_MEMLOCK`):

- Provided buffer ring: `bufferCount * bufferSize` (default 512 × 2048 =
  **1 MiB** per ring).
- Registered send buffers, when engaged: `sendBufferCount * sendBufferSize`
  (default 256 × 2048 = **512 KiB** per ring).
- ZCRX area, when engaged: governed by `zcrxRxBufferSize` and the registration.

With the README's default 8 MiB `ulimit -l`, that is roughly five rings before
exhaustion — fewer if send pools are engaged. Multi-ring topologies will need
either raised limits or smaller per-tier pools. Aggregate memlock accounting
across tiers is not surfaced today; a tier starves another silently when the
limit is hit.

### `useZeroCopySend` silently engages registration

The fixed send pool is built whenever `useZeroCopySend || useRegisteredSendBuffer`
([src/uring.rs:2278](../src/uring.rs#L2278)). A user who turns on zero-copy
send for throughput gets registered-buffer registration whether they asked for
it or not, and pays the memlock for it. The `useRegisteredSendBuffer` flag
governs only whether a probe failure is fatal — it does not govern whether the
pool is built. The two concerns (build the pool; insist on registration) are
conflated in current behavior.

### Probe failure is fatal or silent depending on the flag

`useRegisteredSendBuffer: true` + probe failure → startup aborts
([src/uring.rs:2282–2288](../src/uring.rs#L2282)). Same probe failure with the
flag off (but `useZeroCopySend` on, which still builds the pool) → silent
downgrade to heap `Arc<[u8]>`, observable only after the fact via
`ServerInfo.registeredSendBuffer` / `fixedSendBufferMisses`. The user gets no
pre-start signal that registration did not happen.

### The fixed send pool is ring-local and copy-based

`FixedSendBufferPool::alloc` copies bytes into a slot
([src/uring.rs:1428](../src/uring.rs#L1428)) — it does not avoid the
JS-boundary copy into the pool; it adds one. Its win is entirely kernel-side
(skip per-`SEND_ZC` page pinning). For multi-ring, this means send-pool state
must never travel with an fd on handoff: the pool belongs to the ring, and a
handed-off connection starts fresh in the target ring's pool.

### The receive path has no opt-out

Provided-buffer-ring recv is mandatory; the only "choice" is pbuf-ring vs
legacy `PROVIDE_BUFFERS`, and that choice is automatic and silent. There is no
way to say "this tier should use a smaller/different recv strategy" beyond
`bufferCount`/`bufferSize`/`useRecvBundle`. ZCRX is the one genuinely
alternative recv model, and it is hardware-bound.

### `BGID` is hardcoded

`BGID = 7` ([src/uring.rs:30](../src/uring.rs#L30)) is the buffer-group id the
kernel uses to route recv completions back to the right pbuf-ring. BGIDs are
scoped per ring, so a single ring with one pbuf-ring is fine. **The moment two
rings coexist in the same process, each must use a distinct BGID**, or the
kernel's buffer-group dispatch collides. Hardcoded `7` is an immediate
blocker for multi-ring and the cheapest thing on the list to fix.

### Allocation gaps compound per ring

Per [.design/alloc.md](./alloc.md), the per-tick completion-drain `Vec`
([src/uring.rs:3913](../src/uring.rs#L3913)) and the per-event `event_type`
`String` ([src/uring.rs:4877](../src/uring.rs#L4877)) are the cheap wins on a
single ring. In a multi-ring topology they multiply: N rings means N× the
per-tick allocator traffic, with each ring idling on its own 100 ms timeout.
Closing those gaps before scaling the ring count is the right order.

### The 1:1:1 model is a failure-isolation feature, not just a limitation

Today, one server crashing its worker thread takes down only that server's
connections. A multi-ring topology should preserve that property per tier: a
bulk-ring worker dying must not take the admin tier with it. The current
isolation comes free from the 1:1 model; multi-ring designs that share
resources (a single command dispatcher, shared buffer pools) would erode it.

## Scenarios and desires

The motivating use cases are not throughput-scaling. They are management,
domain, and priority isolation.

### Management domain vs user domain

A service may want one ring for control-plane traffic (admin RPCs, health,
config, metrics scrape) and a separate ring for data-plane traffic (user
requests), so that a misbehaving data plane cannot starve or block the control
plane. Today this is only achievable by running two separate `UringTcpServer`
instances on two ports — which works, but each pays full fixed cost, shares no
infrastructure, and offers no unified routing or observability surface.

Forces this scenario implies:

- Separate failure domains (a data-plane worker crash does not affect
  control-plane).
- Separate budgets (recv buffer pools, send pools, queue depths).
- Separate stats (so a saturated data plane is visible without mixing into
  control-plane counters).
- Possibly separate listen sockets already (the simplest routing rule:
  listener-bound).
- No data plane→control plane interference under load (the kernel does not
  inherently prioritize one ring over another; isolation comes from separate
  threads, separate pools, and backpressure).

### Priority tiers: admin / high / normal / bulk

A single listener accepts connections and routes them to one of several
priority worker rings. Bulk traffic (backups, replication, large transfers)
lives on its own ring so it cannot drown interactive traffic; admin traffic
gets a dedicated, lightly loaded ring for guaranteed responsiveness.

Forces this scenario implies:

- A **routing decision point** (where "this connection is bulk" gets decided).
- A **handoff mechanism** (listener ring → priority ring).
- **Backpressure semantics** when a priority ring is saturated (pause accept?
  reject with a counter? degrade to a lower tier?).
- Per-tier pools, queue depths, and stats.
- A way for the application to know which tier a connection landed on, so
  callbacks can route logic accordingly.
- The expectation that the kernel does not inherently schedule one ring's
  worker thread preferentially over another — priority is expressed through
  isolation and resource sizing, not through kernel scheduling, unless
  explicit CPU scheduling (nice, `SCHED_BATCH`, cgroups) is layered on.

### Bulk / low-priority traffic isolation

A degenerate case of priority tiers: one ring exists specifically to absorb
high-volume, latency-insensitive traffic so it does not perturb the rest. This
ring might deliberately use larger buffers (throughput-oriented), a deeper SQ,
`SQPOLL`/`COOP_TASKRUN` (if measured to help), and aggressive backpressure
that prefers to shed load rather than queue it.

## Why this is conceptually feasible, and why io_uring suits it

The crux: a socket fd is a kernel object, not owned by any ring. **Any ring
can submit recv/send/close against the same fd.** "Accept on ring L, then own
on ring P" is therefore a userspace bookkeeping handoff, not a kernel-level
migration. The fd is just a `u32` handed between workers.

This is one of the things io_uring is genuinely better at than epoll/libuv.
The kernel also offers primitives purpose-built for inter-ring coordination
that ferrings does not yet use:

- `IORING_OP_MSG_RING` / `opcode::MsgRingData`
  ([opcode.rs:1583](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1583)):
  send a message with a tag from one ring's SQ onto another ring's CQ.
- `opcode::MsgRingSendFd`
  ([opcode.rs:1795](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1795)):
  the same, but carrying an fd. The kernel installs the fd into the target
  ring's process and posts a CQE. This is the marquee primitive for
  listener→pool handoff: no userspace channel, no eventfd, no capacity bound
  other than the target ring's SQ depth.
- `IORING_REGISTER_FILES` family (`register_files_sparse`,
  `register_files`, `register_files_update`, `unregister_files`,
  [submit.rs:357/382/399/506](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/submit.rs#L357)):
  install a fixed file table so ops reference a `fixed_fd` instead of a raw
  fd, skipping the per-op `fget` lookup. `FixedFdInstall`
  ([opcode.rs:2070](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L2070))
  can install an accepted fd directly.
- `opcode::AsyncCancel`
  ([opcode.rs:677](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L677)):
  cancel an in-flight SQE. Relevant only for peek-then-handoff routing, where
  the listener must cancel a peek recv before the target ring arms its own.

## What helps in the current architecture

These properties of today's ferrings make multi-ring a tractable extension
rather than a rewrite:

- **Fd-centric model.** Connections are raw `RawFd` + `connection_id`
  ([src/uring.rs:1063](../src/uring.rs#L1063)) and all ops use `types::Fd(fd)`.
  An fd crossing rings is a `u32` in a message. No kernel migration.
- **JS→worker command channel already exists.** `TcpCommand` + `enqueue_command`
  + `wake` ([src/lib.rs:304](../src/lib.rs#L304)) is the exact shape a
  `Handoff` variant would take if one chose the mpsc route instead of
  `MsgRing`.
- **Per-worker isolated state.** `TcpWorkerState`
  ([src/uring.rs:1203](../src/uring.rs#L1203)) owns its own `connections` /
  `id_to_fd` maps, `BufferPool`, and `FixedSendBufferPool`. Priority isolation
  is therefore the default: a saturated bulk ring cannot drain an admin ring's
  buffer pool. This is precisely the property the priority scenario wants.
- **Composable stats.** `TransportStats` is `Arc`'d and `apply_to_info`
  ([src/uring.rs:814](../src/uring.rs#L814)) folds counters into `ServerInfo`.
  Per-tier counters already aggregate cleanly; a tier-scoped reporting surface
  is additive.
- **Thread-per-ring is established.** More priority rings just means more
  `ferrings-io-uring` threads with distinct names. No new structural concept.
- **`SO_REUSEPORT` apply logic** (`set_socket_reuseport`,
  [src/uring.rs:5888](../src/uring.rs#L5888)) is adjacent plumbing, useful if a
  priority tier itself later wants to scale to multiple rings (kernel-load-
  balanced rather than app-directed, so a complement to priority routing, not
  a substitute).
- **The recv/send/send-completion machinery is ring-indifferent.** The body of
  `run_tcp_worker_inner` and its handlers do not assume they are the only ring;
  they assume they own the connections in their own map. That assumption is
  exactly what handoff preserves.

## What needs to change or be built

These are the load-bearing deltas, in roughly increasing complexity.

### Connection ownership transfer

Today `handle_tcp_accept` immediately arms recv on the accepter's own ring
([src/uring.rs:5383](../src/uring.rs#L5383)). A routing tier needs a "do not
recv — route instead" branch: the listener removes the fd from its own
bookkeeping and ships it off before touching the data path. The listener's
close-idle and shutdown sweeps ([src/uring.rs:4185](../src/uring.rs#L4185))
must respect "transferred-out fds are no longer mine" — otherwise a listener
shutdown would close fds now owned by a priority ring. This is the core
correctness work.

### Close ownership

Strict rule: after handoff, only the target ring may close. The listener must
never. Today each worker closes only its own connection fds (the right
instinct), but the transfer must be atomic so there is no window in which both
rings believe they own the fd. Double-close is a kernel-use-after-free; missing
close is an fd leak. The ownership transfer needs to be the single atomic
boundary.

### Handoff backpressure — the real design point

Today `enqueue_command` treats a full channel as a drop and returns `Ok(false)`
([src/lib.rs:310](../src/lib.rs#L310)). That is acceptable for a `Send`; it is
a **leaked fd** for a handoff. On a saturated priority ring, explicit
semantics are required:

- Backpressure the listener (pause `accept_multi` until the target drains), or
- Close the fd with a dedicated counter (`rejectedHandoffs` / `tierSaturated`),
  with the close happening on the listener side before any target owns it.

The `MsgRingSendFd` path sidesteps the userspace-capacity issue but the target
ring's SQ depth is still finite, so backpressure still applies — just at the
SQ level, with the kernel returning `EBUSY`/`ENOMEM` rather than a userspace
`Full`. Whichever path, the behavior under saturation is the most important
decision to make deliberately, and the answer may differ per tier (admin tier
prefers to backpressure; bulk tier prefers to shed).

### Per-tier stats and API surface

`UringTcpServer::info()` returns a single `ServerInfo`
([src/lib.rs:529](../src/lib.rs#L529)); a multi-ring topology wants a map
(listener + one per tier) so "bulk saturated, admin idle" is visible. The data
structures compose; the JS surface (`createTcpServer`,
[index.js:10](../index.js#L10)) needs to expose which tier a connection landed
on so application callbacks can route by priority. The `TcpEvent` shape likely
gains a `tier` field (interacts with the `event_type`-as-discriminator change
noted in [.design/alloc.md](./alloc.md)).

### Routing decision point

Where "this is admin" gets decided. Three shapes, in increasing complexity:

- **Listener-bound (static).** Separate listen sockets per domain (admin port,
  user port, bulk port), each bound to a target ring at config time. Simplest;
  covers the hard admin/user split; no data peeking; routing is implicit in
  which listener accepted. The natural starting point.
- **By source address / port.** A small rules table consulted at accept time.
  Still no data touch; still deterministic and stateless.
- **Peek-then-handoff.** First byte, TLS SNI, HTTP Host, or a protocol-level
  routing header. The listener does one `recv(MSG_PEEK)`, classifies, then
  hands off. Most flexible, most complex, and forces cancellation of the peek
  recv (`AsyncCancel`, [opcode.rs:677](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L677))
  before the target ring arms its own recv — or two rings race on the same
  receive queue. ferrings does no cancellation today, so this is net-new
  machinery. Defer unless a workload demands it.

### Optional but attractive: `IORING_REGISTER_FILES`

Each target ring can install a fixed file table and ops reference a `fixed_fd`
instead of a raw fd, skipping per-op `fget`. For a handoff-heavy design this
matters: recv/send happen continuously after handoff, and fixed fds cut the
per-op cost. `FixedFdInstall` can install the accepted fd into the target's
table as part of taking ownership. This is an enhancement, not a correctness
requirement, but it is the kind of optimization that makes the difference
between "handoff is cheap" and "handoff adds noticeable per-connection cost."

### Distinct BGIDs per ring

The hardcoded `BGID = 7` ([src/uring.rs:30](../src/uring.rs#L30)) is an
immediate blocker. BGIDs are per-ring, so each coexisting ring needs its own.
This is trivial to fix and should be among the first changes regardless of
which multi-ring shape is pursued.

## The handoff flow, worked concretely

A concrete trace of the listener→pool handoff using the kernel-mediated
primitive. This is reference for what the flow would look like, not a
specification.

1. **Listener ring accepts.** `accept_multi` on the listener's ring produces
   a CQE with a new `fd` and a connection id assigned by the listener's
   `handle_tcp_accept`. The listener does **not** call `submit_tcp_recv_multi`
   (the branch that exists today at [src/uring.rs:5383](../src/uring.rs#L5383)
   is the thing that changes).
2. **Listener classifies.** Based on the routing rule (listener-bound, source
   address, or peeked bytes), it picks a target pool ring.
3. **Listener submits `MsgRingSendFd`.** The SQE carries the target ring's fd,
   the accepted `fd`, and a `user_data` tag encoding "this is a handoff, the
   connection id is N, the tier is T." Optionally the fd is installed into the
   target's fixed-file table at this point via `FixedFdInstall`.
4. **Listener forgets the fd.** It removes the fd from its own `connections`
   map (or never inserts it past classification). From this point the listener
   never touches the fd again — no recv, no close, no shutdown sweep.
5. **Target ring receives the CQE.** Its main loop drains the CQE, recognizes
   the handoff op tag, inserts the fd into its own `connections` / `id_to_fd`
   maps, arms `recv_multi` on its own ring, and from here the connection runs
   the existing recv/send/close state machine — unchanged.
6. **Close happens on the target.** When the connection ends, the target ring
   closes the fd and removes it from its own maps. The listener is
   uninvolved.

The mpsc+eventfd alternative replaces step 3 with: listener pushes a
`TcpCommand::Handoff { fd, ... }` into the target's `SyncSender` and calls
`wake()` on the target's eventfd. This reuses today's plumbing verbatim but
introduces a bounded userspace queue (the saturation behavior above applies)
and an extra syscall per handoff. It is the lower-risk first implementation;
`MsgRing` is the better destination.

Two correctness invariants hold regardless of mechanism: (a) the fd is owned
by exactly one ring at any time, with the transfer as the single atomic
boundary; (b) the listener never closes a handed-off fd, and the target never
closes an fd it has not yet received.

## Direction exploration (non-binding)

Possible shapes, offered as food for thought. None of this is decided.

### Shape A: listener + pools as distinct objects

A `UringTcpListener` owns the listen socket and an accept ring, applies
routing rules, and emits handoffs to a configured set of `UringTcpPool`
objects (one per tier). Each pool owns a ring, its buffer pools, its budgets,
and runs the existing recv/send/close machinery — largely today's
`run_tcp_worker_inner` adapted to receive inbound handoffs instead of (or in
addition to) its own accepts.

Configuration shape (illustrative, not a proposal):

```
listener: { host, port, reusePort, route: { ... } }
pools:
  admin: { queueDepth, bufferCount, ..., sendPool: {...}, backpressure: "pause-accept" }
  high:  { ... }
  normal:{ ... }
  bulk:  { queueDepth: 256, bufferSize: 8192, backpressure: "shed", sqpoll: true }
```

Pros: clean separation of "accept and route" from "own and serve"; each pool
is independently sized and observed; the existing worker body is largely
reused. Cons: more concepts in the API surface; routing config needs its own
design; the JS facade has to learn about tiers.

### Shape B: one server, internal fan-out

Keep the single `UringTcpServer` object; add a `tiers` config that internally
spawns the listener + pools. Application callbacks receive a `tier` field on
each event and route logic accordingly.

Pros: smaller API surface change; existing call sites keep working with a
default single tier. Cons: the single object owns a lot; harder to reason
about per-tier failure; less composability for the domain-isolation scenario
where the tiers really are different services.

### Shape C: domain isolation via independent servers, shared observability

Do not build priority routing at all for the domain-isolation case. Keep
separate `UringTcpServer` instances per domain (which works today) and invest
instead in (a) aggregate observability across instances, (b) shared memlock
accounting so two instances do not silently starve each other, and (c)
config presets that make "control plane" vs "data plane" server shapes easy
to declare. Reserve listener→pool routing for the priority-tier case only.

Pros: smallest change to the core; preserves the 1:1 failure-isolation
property cleanly; ships value for the domain-isolation use case without the
ownership-transfer machinery. Cons: does not address priority tiers; two
servers on the same port still need `SO_REUSEPORT` and have no app-directed
routing.

These are not mutually exclusive. Shape C could be the near-term answer for
domain isolation while Shape A is pursued for priority tiers. The ownership
and backpressure work is only needed for A/B.

### Routing-rule exploration

- Static listener-bound routing is almost free and covers most declared
  topologies. It should be the first routing rule regardless of shape.
- Source-address/port rules are a small step up and still avoid data peeking.
- Peek-then-handoff is the flexible-but-expensive option; it should be
  opt-in and should default off until a workload proves the need. If pursued,
  the cancellation machinery (`AsyncCancel`) becomes a first-class concern.

### Backpressure exploration

- "Pause accept" (stop re-arming `accept_multi` on the listener until targets
  drain) is the safest default; it pushes back on the kernel's accept queue
  and eventually on the peer. Works well for admin and high tiers.
- "Shed" (close the fd with a counter) is appropriate for bulk tiers where
  lateness invalidates the work anyway. Needs a clear counter and probably an
  application-visible signal.
- "Degrade tier" (a full high tier falls back to normal) is intellectually
  appealing but complicates the ownership model and the stats; probably not
  worth it initially.

### What probably should happen regardless of shape

A few changes are valuable independent of which direction is chosen:

- Distinct, auto-allocated BGIDs per ring (unblocks any second ring).
- Closing the allocation gaps in [.design/alloc.md](./alloc.md) before scaling
  ring count.
- Surfacing the silent registration-downgrade case (probe outcome observable
  pre-start).
- Aggregate memlock accounting and reporting across rings, so multi-ring
  topologies do not discover the limit by failing.
- Per-tier stats reporting, even if "tiers" initially means "the one tier
  every server has today."

## Open questions and things to measure

- Does `MsgRingSendFd` handoff measure cheaper than mpsc+eventfd on the
  target kernels ferrings targets? Worth a microbenchmark before committing to
  one path.
- How much does `IORING_REGISTER_FILES` + `fixed_fd` actually save per
  recv/send on a handed-off connection? If negligible, skip the complexity.
- For the priority-tier case, is kernel CPU scheduling (nice, `SCHED_BATCH`,
  cgroups) needed on top of ring isolation to make "bulk yields to admin"
  real, or is thread + pool isolation enough? This is an empirical question
  about the scheduler, not the ring.
- What does `SQPOLL` buy (if anything) on a bulk tier with deep queues? The
  current 100 ms `submit_with_args` timeout loop may already be close enough
  to the SQPOLL benefit for interactive tiers.
- What is the right memlock budget guidance for an N-tier topology? Today's
  README cites 8 MiB; a tiered preset library would help.

## Cross-references

- [.design/alloc.md](./alloc.md) — allocation gaps that compound per ring.
- [`src/uring.rs`](../src/uring.rs) — the engine; the file references throughout
  this document point into it.
- [`src/lib.rs`](../src/lib.rs) — the napi/JS surface, including the command
  channel and `ServerInfo` reporting.
- README — current configuration tables, the locked-memory note, and the
  benchmark methodology.
