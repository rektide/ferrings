# fs/promises on ferrings: ring ops reference and direction exploration

This document is the working touchstone for extending ferrings from a TCP/
HTTP transport into also serving a Node.js `fs/promises`-style surface,
backed by the same io_uring machinery.

It is intentionally long and mostly reference, in the same spirit as
[`.design/multi-ring.md`](./multi-ring.md). The intended ratio is roughly
**75–85 % fact-finding and possibility-identifying** (how the current ring
ops mechanism works, what io_uring offers for filesystem operations, how the
two maps onto each other) and **15–25 % direction shaping** (possible paths
forward with tradeoffs, sketched shapes, things to measure). None of the
direction is binding.

Use it as the canonical background when discussing fs work, the Promise-
bridge question, and how a filesystem ring relates to the multi-ring
topology described in `multi-ring.md`.

File references are to `src/uring.rs` unless another path is given. Opcode
references point into the vendored io-uring crate at
`~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/`.

## How the current ring ops mechanism works

Today every ring is a TCP/HTTP transport ring. The mechanism below is the one
an fs ring would inherit, adapt, or replace.

### The op tag and `user_data` packing

Every submitted SQE carries a `user_data` field that the kernel copies
verbatim into the matching CQE. ferrings packs it as

```
(op_u8 << 56) | token_u56
```

with two construction helpers:

- `pack_user_data(op, fd)` — token is a raw fd
  ([src/uring.rs:6191](../src/uring.rs#L6191)).
- `pack_connection_user_data(op, connection_id)` — token is a u32 connection
  id ([src/uring.rs:6195](../src/uring.rs#L6195)).

and one unpacker,
`unpack_user_data(user_data) -> (op_u8, token)`
([src/uring.rs:6199](../src/uring.rs#L6199)).

The op tag is one of five constants
([src/uring.rs:31–35](../src/uring.rs#L31)):

| Constant | Value | Meaning |
|---|---|---|
| `OP_ACCEPT` | 1 | a multishot-accept completion |
| `OP_RECV` | 2 | a recv completion |
| `OP_SEND` | 3 | a send completion (or SEND_ZC notification) |
| `OP_PROVIDE` | 4 | a provide-buffers completion (legacy path) |
| `OP_COMMAND` | 5 | the eventfd read fired (JS queued commands) |

The top byte is op; the low 56 bits are the token. Today the token is either
an fd or a connection id; nothing else is encoded.

### Submission: SQE builders, push, submit

SQEs are built by per-purpose helpers, each setting `opcode`, fields, and
`user_data`:

- `submit_accept_multi` ([src/uring.rs:6004](../src/uring.rs#L6004)) — multishot
  accept on the listen fd.
- `submit_tcp_recv_multi` / `build_tcp_recv_multi_entry`
  ([src/uring.rs:6029](../src/uring.rs#L6029),
  [6064](../src/uring.rs#L6064)) — multishot recv with buffer-select.
- `build_send_entry` ([src/uring.rs:6130](../src/uring.rs#L6130)) — SEND or
  SEND_ZC, optionally with a registered buffer index.
- `submit_command_read` ([src/uring.rs:5196](../src/uring.rs#L5196)) — an
  `opcode::Read` of 8 bytes from the eventfd into `command_counter`, tagged
  `OP_COMMAND`. This is how the worker wakes on JS commands.

All of these funnel through `push_entry`
([src/uring.rs:6158](../src/uring.rs#L6158)), which pushes onto the SQ and
calls `ring.submit()` if the SQ is full. The main loop calls `ring.submit()`
once more at the end of each tick ([src/uring.rs:4022](../src/uring.rs#L4022)).

### Completion: drain, dispatch, re-arm

Each tick, the worker collects the CQ into a `Vec` and dispatches by op tag
([src/uring.rs:3913–4019](../src/uring.rs#L3913)):

```rust
let completions: Vec<_> = ring
    .completion()
    .map(|cqe| (cqe.user_data(), cqe.result(), cqe.flags()))
    .collect();

for (user_data, result, flags) in completions {
    let (op, token) = unpack_user_data(user_data);
    match op { OP_ACCEPT => ..., OP_RECV => ..., OP_SEND => ..., ... }
}
```

The handlers are **stateful re-arming loops**. `handle_tcp_accept` arms a recv
on the newly accepted fd ([src/uring.rs:5383](../src/uring.rs#L5383));
`handle_tcp_recv` re-arms recv when `!cqueue::more(flags)`
([src/uring.rs:4894](../src/uring.rs#L4894)); `handle_tcp_send` advances the
send offset and either re-sends or completes
([src/uring.rs:4909](../src/uring.rs#L4909)). Each op begets the next op on
the same fd/connection until close. This is the load-bearing assumption of
the current mechanism: an accepted connection lives a multi-step lifecycle on
one ring, driven by its own re-arming handlers.

### The JS → worker command channel

JS hands work to a worker through a bounded `mpsc::SyncSender<TcpCommand>`
plus an eventfd (`enqueue_command` + `wake`,
[src/lib.rs:304–319](../src/lib.rs#L304)). The worker, woken by its eventfd
read completing (the `OP_COMMAND` branch), drains the channel in
`drain_tcp_commands` ([src/uring.rs:4040](../src/uring.rs#L4040)) and re-arms
the eventfd read. The `TcpCommand` enum
([src/uring.rs:1038](../src/uring.rs#L1038)) is `Send` / `SendBatch` /
`SendAndClose` / `SendBatchAndClose` / `Close` — all connection-targeted.

This channel is the natural shape for any JS-driven one-shot op.

### The worker → JS event path

Completions that the application cares about are turned into `TcpEvent`
structs and pushed through a `TcpEventEmitter`
([src/uring.rs:1297](../src/uring.rs#L1297)) wrapping a
`ThreadsafeFunction`. The sink is one of `None` / `Single` (one event per
call) / `Batch` (vector per call, flushed at batch size or end of tick)
([src/uring.rs:224](../src/lib.rs#L224)). The TSF is **fire-and-forget**:
JS receives the event but does not resolve any per-event Promise.

### Wake/wait timing

The worker parks in `wait_for_completions`
([src/uring.rs:6171](../src/uring.rs#L6171)) — a `submit_with_args` with a
100 ms `Timespec`, falling through on `ETIME`. So idle workers wake at most
every 100 ms on their own, and immediately when an eventfd write, an accept,
a recv, or a send completion lands. No `SQPOLL`.

### What the mechanism assumes

The current dispatch is shaped by a set of assumptions an fs surface would
not share:

1. **Stateful re-arming per connection.** Each handler submits the next op.
   fs ops are **one-shot request/response** — one SQE, one CQE, done.
2. **Connection-centric tokens.** The token is an fd or connection id. fs
   needs **per-request correlation** (a request id that maps to a Promise
   resolver and any output buffer).
3. **Five fixed op tags.** The op byte is a small closed enum. fs would add
   many more tags (STATX, UNLINKAT, LINKAT, …) or move to a different
   scheme.
4. **Fire-and-forget TSFN.** Events flow to JS but do not settle Promises.
   fs needs **per-request Promise resolution**.
5. **Listening socket bound to the ring.** The whole loop is built around
   accept/recv/send. fs has no listener; work arrives only through the
   command channel.

These are the five mismatches any fs design has to address.

## What io_uring offers for filesystem operations

The relevant kernel opcodes, as exposed by the io-uring crate 0.7.12
ferrings already depends on. The table maps the Node `fs/promises` surface to
io_uring opcodes, marks registered/fixed-buffer applicability, and gives the
fallback when no opcode exists.

| Node fs/promises API | io_uring opcode (crate 0.7.12) | Registered buffer? | Fallback if no op | Notes |
|---|---|---|---|---|
| `stat` / `lstat` | `Statx` ([opcode.rs:856](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L856)) | no — raw `*mut statx` | — | `AT_SYMLINK_NOFOLLOW` for lstat; output is `struct statx` (~256 B) held in the request struct |
| `open` / `openSync` | `OpenAt` ([opcode.rs:774](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L774)) / `OpenAt2` ([opcode.rs:1134](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1134)) | n/a (returns fd) | — | `OpenAt2` for `RESOLVE_*` path-resolution flags |
| `opendir` | `OpenAt` | n/a | — | returns a directory fd |
| `close` | `Close` ([opcode.rs:805](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L805)) | n/a | — | |
| `read` / `createReadStream` | `Read` ([opcode.rs:895](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L895)) / `Readv` / `ReadFixed` ([opcode.rs:235](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L235)) | **yes** (`ReadFixed`) | — | registered buffer pool viable here |
| `write` / `appendFile` / `createWriteStream` | `Write` ([opcode.rs:945](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#S945)) / `Writev` / `WriteFixed` ([opcode.rs:278](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L278)) | **yes** (`WriteFixed`) | — | registered buffer pool viable |
| `copyFile` | `Splice` ([opcode.rs:1192](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1192)) or read+write loop | yes (kernel-side) | — | `Splice` moves bytes kernel-side without crossing into userspace |
| `fsync` / `fdatasync` | `Fsync` ([opcode.rs:207](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L207)) / `SyncFileRange` ([opcode.rs:391](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L391)) | n/a | — | |
| `truncate` / `ftruncate` | `Ftruncate` ([opcode.rs:2095](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L2095)) | n/a | — | |
| (sparse preallocation) | `Fallocate` ([opcode.rs:749](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L749)) | n/a | — | not in Node surface but useful |
| `unlink` / `rm` (file) | `UnlinkAt` ([opcode.rs:1375](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1375)) | n/a | — | |
| `rmdir` | `UnlinkAt` + `AT_REMOVEDIR` | n/a | — | flag variant of unlink |
| `mkdir` | `MkDirAt` ([opcode.rs:1400](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1400)) | n/a | — | `mkdtemp` needs a userspace retry loop on top |
| `symlink` | `SymlinkAt` ([opcode.rs:1423](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1423)) | n/a | — | |
| `link` / `hardlink` | `LinkAt` ([opcode.rs:1446](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1446)) | n/a | — | |
| `rename` | `RenameAt` ([opcode.rs:1343](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1343)) | n/a | — | |
| `chmod` / `fchmod` / `lchmod` | **none** | n/a | syscall (`fchmodat` / `fchmod`) | not in io_uring |
| `chown` / `fchown` / `lchown` | **none** | n/a | syscall (`fchownat` / `lchown`) | not in io_uring |
| `utimes` / `futimes` / `lutimes` | **none** | n/a | syscall (`utimensat`) | not in io_uring |
| `realpath` | **none** | n/a | syscall (userspace path resolution) | inherently a userspace walk |
| `readlink` | **none** | n/a | syscall (`readlinkat`) | could attempt `Read` on an `O_PATH` fd, fragile |
| `readdir` / `opendir`+read | **none in crate** | n/a | syscall (`getdents64`) | `IORING_OP_GETDENTS` not in crate 0.7.12; raw opcode would be fragile and version-dependent |
| `getxattr` / `fgetxattr` | `GetXattr` / `FGetXattr` ([opcode.rs:1528](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1528)) | no | — | |
| `setxattr` / `fsetxattr` | `SetXattr` / `FSetXattr` ([opcode.rs:1554](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L1554)) | no | — | |
| `listxattr` | **none** | n/a | syscall (`listxattr`) | |
| `removexattr` | **none** | n/a | syscall (`removexattr` / `removexattrat`) | |
| `watch` / `watchFile` | **none** | n/a | inotify fd + `PollAdd` ([opcode.rs:328](~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/io-uring-0.7.12/src/opcode.rs#L328)), or a thread | inotify is not a first-class io_uring producer; `PollAdd` on an inotify fd is workable |

The honest summary: a substantial slice of the hot fs surface — stat, open,
close, read, write, unlink, rmdir, mkdir, link, symlink, rename, truncate,
fsync, fallocate, splice-based copyFile, xattr get/set — has direct io_uring
opcodes in the crate. A meaningful slice — chmod, chown, utimes, readdir,
realpath, readlink, listxattr, removexattr, watch — does not, and would run
as ordinary syscalls on a worker thread.

### Registered-buffer applicability, per op

Following the discussion in
[`.design/multi-ring.md`](./multi-ring.md) and confirmed against the crate:

- **`Statx`** cannot use registered buffers or provided buffer rings. It
  takes a raw `*mut statx` written to `sqe.off`; the builder exposes no
  `buf_index`. The output struct lives inline in the request struct.
- **`Read` / `Write`** are the ops that benefit from registered/fixed
  buffers. A `ReadFixed`/`WriteFixed` path analogous to ferrings'
  `FixedSendBufferPool` ([src/uring.rs:1391](../src/uring.rs#L1391)) is
  viable for `createReadStream` / `createWriteStream` style workloads where
  buffers cycle through a pool.
- **Path-only ops** (`UnlinkAt`, `LinkAt`, `MkDirAt`, `SymlinkAt`,
  `RenameAt`) take `*const c_char`; no buffer index applies. Their only
  memory cost per request is the `CString` (held until completion).

So registered buffers matter for fs **only on the read/write path**; for the
metadata and namespace ops, the request struct carries a path string (and for
statx, an output struct) and nothing else.

## How the current mechanism maps — and does not — onto fs

The five assumptions enumerated in the mechanism section each become a design
decision for an fs surface.

### One-shot vs re-arming

Current handlers submit the next op. fs handlers would submit one SQE, wait
for its single CQE, settle the Promise, and drop the request. No re-arm. This
is *simpler* per handler but means the dispatch loop gains a per-op request
lookup that the TCP path does not have.

### Per-request correlation

The token field is 56 bits — plenty for a monotonic request id. An fs op tag
(`OP_STATX`, `OP_UNLINKAT`, …) plus a request id in the token field reuses
the existing packing scheme verbatim. The worker keeps a request registry
(`HashMap<u64, FsRequest>` or a slot slab) so the completion handler can find
the originating request, read out any result (the statx struct, or just
success/failure), and signal JS.

The current code has no such registry — completion state lives in the
connection map. A request registry is net-new.

### Promise resolution vs fire-and-forget

The `TcpEventEmitter` TSFN delivers events but settles nothing. fs Promises
need a resolver per request. The two main bridges (discussed with tradeoffs
below) are a TSFN-plus-JS-deferred-map, or napi `AsyncTask`/Promise-returning
methods. The former matches the existing pattern exactly; the latter has a
threadpool-blocking risk.

### Path and output-buffer lifetime

Path-taking opcodes need a `CString` that outlives submit. `Statx` needs a
`struct statx` that outlives submit. The request struct must own both until
the completion is reaped, then drop them. This is the same technique the
current code uses to hold send buffers in `Connection` structs
([src/uring.rs:1174](../src/uring.rs#L1174)) — just per-request instead of
per-connection.

### No listener

An fs worker has no listen socket and no accept loop. All work arrives
through the command channel. Structurally this is the TCP worker's
`OP_COMMAND` path with the TCP-specific commands removed and fs commands
added. The wake mechanism (eventfd read, `OP_COMMAND` dispatch) is reusable
unchanged.

## Subtleties worth carrying forward

### `user_data` is the only per-op correlation channel

The kernel gives back exactly one piece of per-op information in the CQE:
`user_data`. (Plus `result`, `flags`, and for `buffer_select` ops a buffer
id.) Any per-request context that cannot be reconstructed from the request id
must live in a userspace registry keyed by that id. This is fine — 56 bits
is more than enough — but it means the registry is load-bearing for
correctness, and a dropped or mishandled CQE leaks a registry entry. The TCP
path does not have this problem because connection state is keyed by fd,
which the kernel also gives back.

### `Statx` output is not a Node `Stats`

The kernel produces a `struct statx`. Node's `fs.Stats` has a different shape
(birthtime, `isBlockDevice` predicates, `dev`/`ino`/`mode` naming, the
bigint variant). The translation is mechanical but non-trivial and must
happen before the Promise resolves. Building the JS-facing `Stats` object on
the Rust side (a `#[napi(object)]` mirroring Node's shape) and shipping it
through the completion TSFN matches the existing pattern of shipping
`TcpEvent` structs.

### Errors are negative results

io_uring returns negative `errno` in `cqe.result` on failure. The current
code maps this via `io::Error::from_raw_os_error(-result)`
([src/uring.rs:3174](../src/uring.rs#L3174)). The fs path would do the same
and surface it as a rejected Promise with an `ERR_FS_*`-style code, matching
Node's error shapes where practical.

### Batching is the real io_uring win for fs

Node's `fs/promises` API is per-call. Taken naively, that is one
submit-and-reap per op, which gives io_uring little advantage over a
threadpool syscall. The advantage appears when the fs worker **batches**:
drain all pending commands from the channel, push N SQEs, single
`ring.submit()`, reap N CQEs in one drain. The existing eventfd-wakeup +
`drain_tcp_commands` pattern naturally supports this — it already drains the
whole channel before re-arming the eventfd read. fs batching rides the same
shape.

### Allocation pressure scales with request rate, not connection count

In the TCP world, allocations scale with connections (a bounded set). In the
fs world, allocations scale with request rate (potentially unbounded). The
per-request `CString` (for path ops), the per-request `struct statx` (for
stat), and the per-request registry entry are all churn. A request slab plus
the [`.design/alloc.md`](./alloc.md) completion-drain reuse matter more here
than in the TCP path.

### Fallback ops dilute the io_uring story

chmod/chown/utimes/readdir/realpath cannot go through io_uring. They run as
ordinary syscalls on the worker thread, which is exactly what Node's libuv
already does. For those ops, ferrings offers no performance advantage — only
API uniformity. The design must be honest about which ops are
io_uring-accelerated and which are threadpool-equivalent, or it will oversell
itself.

## Ways forward, with tradeoffs

The direction-shaping core. None of this is decided.

### Decision 1 — where the fs ring lives

**Option A: dedicated fs worker (new ring, new thread).** A third worker
variant alongside the HTTP/TCP/echo ones, with its own ring, its own
mpsc+eventfd command channel (reusing `submit_command_read` /
`wake_event_fd` verbatim), and its own completion TSFN. The TCP workers are
untouched. The fs worker loop is the TCP loop minus accept/recv/send, plus
the fs op tags and the request registry.

- *Pros:* cleanest separation; no risk to the TCP fast path; reuses the
  established worker pattern; consistent with the multi-ring topology in
  `multi-ring.md` (an fs worker is just another non-listening ring).
- *Cons:* a second always-on thread and its memlock budget when fs is used
  alongside TCP; another subsystem to configure and observe.

**Option B: share a TCP worker's ring.** Multiplex fs ops onto an existing
worker's ring by polling the fs command channel alongside the TCP channel
and adding fs op tags to the dispatch.

- *Pros:* no extra thread; one ring to rule all work.
- *Cons:* invasive — the TCP loop is shaped around accept/recv/send and a
  shared connection map; coupling fs into it risks the TCP fast path; the
  combined worker is harder to reason about; hard to size differently for fs
  vs TCP load.

**Option C: per-op short-lived ring.** Create a ring per fs op, submit, wait,
destroy.

- *Rejected.* Ring setup is not free (`io_uring_setup`, mmap of SQ/CQ/drop
  areas); doing it per op throws away every benefit. Listed only to be
  dismissed.

Option A is the clear analog to the existing structure and the only one that
preserves the isolation properties the multi-ring direction depends on.

### Decision 2 — the Promise bridge

**Option A: TSFN + JS-side deferred map.** JS creates a Promise, stores its
resolver in a `Map<requestId, {resolve, reject}>`, and calls a native
`fsSubmit(op, requestId, args...)` that enqueues to the fs worker. A single
shared TSFN delivers completion events `{requestId, result|errno, stats?}`.
JS looks up the resolver and settles. No libuv-threadpool blocking.

- *Pros:* matches `TcpEventEmitter` exactly; never blocks a threadpool
  worker; batches naturally (many completions per TSFN call); the JS side is
  a thin, auditable layer.
- *Cons:* a JS `Map` lookup per completion; the JS surface is hand-written
  rather than auto-derived from `#[napi]` signatures.

**Option B: napi `AsyncTask` / Promise-returning `#[napi]` methods.** Each
fs function is a `#[napi]` method returning `Promise<T>`. The task submits
the SQE and waits for the completion.

- *Pros:* idiomatic napi surface; per-call signatures auto-generate the
  types.
- *Cons:* `AsyncTask` runs on the libuv threadpool. If the task blocks
  waiting for the io_uring completion, it holds a threadpool worker per
  pending op — defeating the io_uring benefit and reintroducing libuv
  threadpool starvation under load. To avoid that, the task would have to
  submit-then-yield and be woken by the TSFN completion, at which point it
  has reinvented Option A with extra steps.

Option A is the better fit. Option B's threadpool-blocking is the deciding
factor: the whole point of io_uring is to avoid exactly that.

### Decision 3 — registered buffers for read/write

When `read`/`write` arrive, decide whether to back them with a registered
buffer pool like `FixedSendBufferPool`.

- *Without registration:* each read allocates a Vec for the output (one heap
  alloc per read), passed to JS as a `Buffer`. Simple; matches the
  recv-copy story in [`.design/alloc.md`](./alloc.md).
- *With registration:* a `ReadFixed`/`WriteFixed` pool cycles pre-registered
  pages. Avoids per-op page pinning on the kernel side (the same win as
  registered send buffers). User-space still copies once at the JS boundary.

For a streaming workload (`createReadStream`/`createWriteStream`), a
registered pool is worth it. For one-shot small reads, the overhead of pool
management probably isn't. This decision can be deferred until read/write
land; stat/namespace ops do not need it.

### Decision 4 — how fallback ops run

chmod/chown/utimes/readdir/realpath/readlink/listxattr/removexattr have no
io_uring opcode. Options:

- *Inline on the fs worker thread:* call the syscall directly when the
  command is drained, post the result through the same TSFN. Simple; the
  worker thread blocks briefly per fallback op, which could delay
  completions for io_uring ops behind it.
- *Dedicated fallback thread / small threadpool:* run fallback syscalls off
  the io_uring worker so they cannot delay io_uring completions. More
  machinery; closer to libuv's own model.
- *Hybrid:* inline by default, with a configurable threshold that spills to
  a fallback pool under load.

The inline path is the right starting point; the spill path is a
follow-up if measurements show fallback ops perturbing io_uring latency.

### Decision 5 — batching granularity

The fs worker can drain the whole command channel and submit all SQEs in one
`ring.submit()`, reaping a batch of CQEs per tick. This is the io_uring
advantage and the existing pattern supports it. The tradeoff is latency:
holding commands to batch increases throughput at the cost of per-op
latency. A configurable batch window (or a "submit immediately if the channel
is empty after drain" rule) lets the design favor throughput or latency
without code changes.

## Relation to the multi-ring topology

An fs worker fits cleanly into the multi-ring direction in
[`.design/multi-ring.md`](./multi-ring.md):

- It is **another non-listening ring** in the topology. If ferrings moves to
  a listener/pool split, the fs worker is a peer of the priority pools — it
  just takes work from a command channel instead of from handoff.
- It must have a **distinct BGID** if it ever uses provided-buffer-ring recv
  (it mostly will not — fs read uses fixed/owned buffers, not pbuf-ring).
  The multi-ring doc's note about hardcoded `BGID = 7`
  ([src/uring.rs:30](../src/uring.rs#L30)) applies here in anticipation.
- It carries **its own `TransportStats`** and should report through the same
  tiered `ServerInfo` surface the multi-ring direction proposes. fs stats
  (ops submitted, ops completed, fallback-syscalls, batch sizes,
  registry size) are a new counter family alongside the TCP ones.
- The **Promise bridge does not interact with priority routing.** fs ops are
  not "accepted" and do not get handed off; they are submitted directly by
  JS. So the fs worker is a sink for command-channel work, not a participant
  in listener→pool routing.

In short, building the fs worker as a self-contained command-channel-driven
ring now keeps it consistent with the multi-ring future and avoids any
special-casing later.

## What should probably happen regardless of shape

- A **request registry / slab** keyed by request id, with deterministic
  cleanup on completion and on worker shutdown. This is load-bearing for
  correctness and is net-new machinery.
- **Per-op-type SQE builders** for the io_uring-backed fs ops
  (`build_statx_entry`, `build_unlinkat_entry`, …) mirroring `build_send_entry`
  ([src/uring.rs:6130](../src/uring.rs#L6130)).
- **`user_data` op-tag extension** for fs ops. The top-byte scheme leaves
  room (`OP_ACCEPT..OP_COMMAND` use 1–5; fs tags can start at, say, 16).
- **Stats translation** for `struct statx` → JS `Stats`, decided once and
  shared by `stat`/`lstat`.
- **Honest documentation** of which ops are io_uring-backed vs
  syscall-fallback, surfaced in capabilities and stats.
- The allocation-gap fixes from [`.design/alloc.md`](./alloc.md) (especially
  the completion-drain `Vec` reuse) carry straight over to the fs worker and
  matter more at high request rates.

## Open questions and things to measure

- Does a single fs worker saturate before io_uring's batching pays off, or is
  one fs ring enough for typical Node fs loads? The TCP benchmarks suggest
  one ring handles a lot; fs may differ because op costs vary wildly (stat is
  fast, fsync is slow, copyFile via splice is throughput-bound).
- How much does `ReadFixed`/`WriteFixed` registration save for streaming
  workloads vs the pool-management cost? Measure before committing.
- For fallback ops, does inline-on-the-worker perturb io_uring completions
  measurably, or is it negligible? This decides whether the fallback-thread
  option is worth building.
- Is the JS `Map`-deferred bridge measurably slower than a hypothetical
  `AsyncTask` bridge for small ops? Likely not, but worth confirming before
  locking in the surface.
- Should the fs worker expose a separate queue depth and command-channel
  capacity from TCP, or share defaults? fs workloads may want larger
  command channels (high request rate) and smaller queue depth (no
  re-arming).

## Cross-references

- [`.design/multi-ring.md`](./multi-ring.md) — the multi-ring topology an fs
  worker joins as a non-listening ring; the BGID, stats, and isolation
  discussion applies here.
- [`.design/alloc.md`](./alloc.md) — allocation gaps that matter more at fs
  request rates; the completion-drain reuse and request-slab discussion.
- [`src/uring.rs`](../src/uring.rs) — the engine; the file references
  throughout this document point into it.
- [`src/lib.rs`](../src/lib.rs) — the napi/JS surface and command channel
  shape an fs surface would mirror.
- README — current configuration tables and the locked-memory note, which
  apply to any new ring.
