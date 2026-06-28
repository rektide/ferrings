# ferrings source structure

The concrete source/repo tree for the architecture in
[`architecture.md`](./architecture.md). That document carries the reasoning and
the unifying abstractions; this one carries the directory layout, what each
module owns, where today's code in `src/uring.rs` and `src/lib.rs` moves to, the
dependency rules, and the migration sequencing.

The crate is two files today: `src/lib.rs` (603 lines, the NAPI surface) and
`src/uring.rs` (6700 lines, everything else). The target below unfuses the
"server = ring = thread = transport" knot into six layers (L0 kernel … L5 JS;
see [architecture.md](./architecture.md) §synthesis-in-one-picture).

File references are to `src/uring.rs` unless another path is given.

## The target source tree

```
src/
  lib.rs                       // crate root: mod declarations + re-exports only

  napi/                        // L4 — the FFI boundary; everything #[napi]-annotated
    mod.rs
    options.rs                 //   ServerOptions, TcpServerOptions, FsOptions, RingOptions,
                               //   ZcrxProbeOptions, RouteOptions            (lib.rs:72-125)
    info.rs                    //   ServerInfo, RingInfo, Capabilities, ZcrxProbe  (lib.rs:15-186)
    events.rs                  //   TcpEvent, TcpSend, FsCompletion, callback
                               //   typedefs, TcpEventSink                    (lib.rs:188-228)
    tcp.rs                     //   UringTcpServer / UringTcpListener / UringTcpPool (lib.rs:380-532)
    http.rs                    //   UringHttpServer, UringTcpEchoServer       (lib.rs:328-378, 534-578)
    fs.rs                      //   UringFs                                    (NEW)
    caps.rs                    //   capabilities(), zcrxProbe() free fns      (lib.rs:580-588)

  core/                        // L1 — runtime-agnostic io_uring engine.
                               //      NO napi, NO sockets, NO files, NO knowledge of ring count
    mod.rs
    error.rs                   //   UringError                                (448-466)
    op.rs                      //   op-class tag space + ranges (net/fs/control),
                               //   user_data pack/unpack, token kinds        (31-35, 6191-6206)
    ring.rs                    //   Ring builder (plain vs zcrx setup flags), push_entry,
                               //   submit, wait_for_completions, build_send_entry (2153, 6103-6180)
    driver.rs                  //   THE generic worker loop: submit→wait→drain→dispatch→
                               //   maintain→re-submit; WorkerReady; shutdown drain.
                               //   Parameterized by a domain dispatch table  (unifies 1046, 2827-4039)
    command.rs                 //   generic SyncSender + eventfd command channel + drain
                               //   (de-TCP'd enqueue/wake/drain)             (4040-4137, lib.rs:304-319)
    stats.rs                   //   counter primitives, saturating_u32, per-ring/per-tier
                               //   aggregation                               (814-1044)
    buffers/
      mod.rs                   //   BufferPool facade, ReceivedBuffer         (1592, 1675-1780)
      bgid.rs                  //   process-level BGID allocator (kills hardcoded 7) (30)
      provided_ring.rs         //   ProvidedBufferRing                        (1461-1604)
      legacy.rs                //   LegacyProvidedBuffers                     (1605-1674)
      fixed.rs                 //   FixedBufferPool (send today; ReadFixed/WriteFixed for fs) (1391-1460, 5190)
      memlock.rs               //   RLIMIT_MEMLOCK budget accounting across rings (NEW)

  caps/                        // L1 — capability + probe layer (uses transient rings)
    mod.rs
    probe.rs                   //   capabilities, probe_capabilities, registered-send /
                               //   cqe32 probes                              (1781, 2087-2243)

  zcrx/                        // L1 — zero-copy receive, hardware-bound, self-contained
    mod.rs
    abi.rs                     //   IoUringZcrx* ABI structs + ZCRX constants (51-118, 68-118)
    region.rs                  //   MappedRegion, page_size / align_to_page   (166-214, 2077-2086)
    registration.rs            //   ZcrxRegistration, ZcrxPacket, build_zcrx_ring (215-447, 2153)
    probe.rs                   //   zcrx_probe, select_zcrx_queue, ethtool/iface helpers (1810-2076, 6253-6329)

  topology/                    // L2 — multi-ring composition: how rings relate (NEW)
    mod.rs
    ring_set.rs                //   the set of rings in a process; lifecycle; aggregate stats view
    handoff.rs                 //   fd ownership transfer: MsgRingSendFd + mpsc fallback; invariants
    routing.rs                 //   routing rules: listener-bound / source-addr / peek; decision point
    backpressure.rs            //   saturation policy: pause-accept / shed / degrade
    fixed_files.rs             //   IORING_REGISTER_FILES fixed-fd tables (optional accel)

  net/                         // L3 — socket domain (today's transports), on core + topology
    mod.rs
    config.rs                  //   ServerConfig, TcpServerConfig, validate_*  (469-795)
    socket.rs                  //   bind_tcp_listener, sockopts, peer_info, addr conv (5750-6002, 6330-6396)
    connection.rs              //   Connection, TcpConnection, TcpPendingSend, TcpSendData,
                               //   TcpWorkerState (the per-conn state machine) (1063, 1163-1296)
    emitter.rs                 //   TcpEventEmitter (fire-and-forget sink)     (1297-1390)
    listener.rs                //   accept ring: accept_multi + classify + handoff-or-serve (5349-5443)
    pool.rs                    //   serving ring: recv/send/close over owned/handed-off fds
                               //   (the dispatch table for the driver)        (4388-5348)
    command.rs                 //   TcpCommand, TcpSendCommand, drain_tcp_commands (1033-1045, 4040)
    http/mod.rs                //   HttpRequestProbe, fixed-response worker, make_response (1118-1162, 5349-5749, 6181)
    echo/mod.rs                //   native echo worker dispatch table          (3200-3392, 4512-4799)

  fs/                          // L3 — filesystem domain, on core (NEW; see fs.md)
    mod.rs
    config.rs                  //   FsConfig (queue depth, command capacity, batch window, registration)
    op.rs                      //   FsOp request enum + fs op tags (OP_STATX..)
    request.rs                 //   request registry/slab keyed by request id; path/output lifetime
    builders.rs                //   build_statx_entry, build_openat_entry, build_read_entry, ...
    worker.rs                  //   fs dispatch table for the driver (one-shot, batched)
    promise.rs                 //   promise-bridge sink (requestId + result + stats)
    stat.rs                    //   struct statx -> JS Stats translation
    fallback.rs                //   chmod/chown/utimes/readdir/... syscall path (inline; optional spill)

  tests/                       // (optional) integration tests that span modules; unit #[cfg(test)]
                               //   stays beside its module instead of one tests block (6414)
```

JavaScript and tooling (repo root):

```
index.js                       // wires native binding + the two facades
native.js / native.d.ts        // napi-generated (unchanged)
index.d.ts                     // hand-curated public type surface
lib/                           // NEW: JS facades grouped, instead of loose root files
  tcp-transport.js             //   (moved from ./tcp-transport.js)
  fs-promises.js               //   NEW: node:fs/promises-shaped adapter over UringFs
  zcrx-smoke.js                //   (moved from ./zcrx-smoke.js)
bin/ferrings.js                // CLI (unchanged)
benchmark/  examples/  test/   // unchanged in place
.design/                       // the design corpus (see §design-corpus)
```

## Dependency rules

Strict, one-way, enforced by module visibility. A lower layer never names a
higher one.

```
napi      →  net | fs | caps | zcrx              (FFI wrappers over domains)
net       →  topology → core                     (a streaming socket domain)
fs        →  core                                (a request/response domain; joins topology
                                                  only as a non-listening ring)
caps      →  core ;   zcrx →  core
topology  →  core
core      →  (kernel: io-uring crate + libc only)
```

Three rules make the structure hold:

1. **`core` is domain-blind.** It must compile with neither `net` nor `fs`
   present. No socket type, no path type, no Promise, no `#[napi]`, and no
   constant that assumes one ring. If something in `core` "knows" it is serving
   TCP, it is in the wrong layer.
2. **`net` and `fs` never reference each other.** They are siblings over `core`.
   Adding fs touches `fs/` + `napi/fs.rs` + `lib/fs-promises.js` and nothing in
   `net/`.
3. **The cross-cutting allocators live in `core`, the relations live in
   `topology`.** BGID/memlock/stats are `core` (every ring draws from them);
   handoff/routing/backpressure/fixed-files are `topology` (they are *about* more
   than one ring). `fs` depends on the first group and barely on the second.

## How the two files unfuse

`src/uring.rs` is read as four interleaved concerns that the tree separates:

- **Engine** (ring, submission, buffers, command channel, stats, op packing) →
  `core/`. This is the half fs reuses wholesale.
- **ZCRX + caps** (already cohesive blocks, [68](../src/uring.rs#L68)-447,
  1781-2243) → `zcrx/`, `caps/`. Move wholesale.
- **Socket transport** (config, sockets, connection state, the six `run_*_inner`
  bodies, handlers, emitter) → `net/`, with the loop skeleton lifted into
  `core/driver.rs`.
- **NAPI surface** (`src/lib.rs` in full) → `napi/`.

`src/lib.rs` splits cleanly along its existing seams: the `#[napi(object)]`
structs ([lib.rs:15-228](../src/lib.rs#L15)) → `napi/{options,info,events}.rs`;
the server classes ([lib.rs:328-578](../src/lib.rs#L328)) →
`napi/{tcp,http}.rs`; the free functions ([lib.rs:580-603](../src/lib.rs#L580))
→ `napi/caps.rs`. The `NativeServer`/`TcpNativeServer` handle structs
([lib.rs:230-326](../src/lib.rs#L230)) become thin wrappers over
`topology::ring_set` once multi-ring lands; until then they move beside their
classes.

## The `.design/` corpus structure

The design docs are now a real corpus and get a small hierarchy of their own:

```
.design/
  README.md          // one-line index + reading order               (NEW)
  architecture.md    // apex: synthesis, layering, abstractions, roadmap (NEW)
  structure.md       // this file: the source tree + module map
  multi-ring.md      // reference: ring topology, handoff, isolation
  fs.md              // reference: filesystem domain
  alloc.md           // reference: per-ring allocation gaps
```

`architecture.md` is the entry point and the only doc that *commits* to
decisions; the three reference docs stay 75 % fact-finding and inform individual
layers (see [architecture.md](./architecture.md) §how-each-doc-maps). This file
is the bridge between them and the code.

## Migration sequencing

Each step compiles and keeps `npm test` green; do not move and rewrite in the
same step. This expands the roadmap in [architecture.md](./architecture.md)
§roadmap into file-level moves.

1. **Phase 0 — alloc fixes in place.** Land the [alloc.md](./alloc.md) wins
   (completion-drain reuse, `event_type` as an enum not a `String`) in today's
   `uring.rs`. No move yet; smallest diff; protects the benchmark before reorg.
2. **Phase 1 — carve `core/`, `zcrx/`, `caps/` by pure code motion.** Pull the
   engine, ZCRX, and caps blocks out as `pub(crate)` re-exports. The six worker
   bodies still call the same paths. Tests unchanged.
3. **Phase 2 — carve `net/` and extract `core/driver.rs`.** Move config, socket,
   connection, emitter, and the http/tcp/echo bodies into `net/`; then refactor
   the six `run_*_inner` loops into one driver parameterized by a `net` dispatch
   table. After this, `uring.rs` is gone and `lib.rs` is just `napi/` + `mod`
   decls. This is the one behavior-bearing step — guard with the full transport
   suite.
4. **Phase 3 — process-scoped allocators.** Replace `BGID = 7` with
   `core/buffers/bgid.rs`; add `core/buffers/memlock.rs`; generalize
   `core/stats.rs` to per-ring. Independently valuable; unblocks any second ring.
5. **Phase 4 — add `fs/` + `napi/fs.rs` + `lib/fs-promises.js`.** New code on
   stable `core`; touches no `net/` file. Begin with stat/open/close/read/write/
   unlink; defer fixed read/write buffers and the fallback spill-thread.
6. **Phase 5 — add `topology/`.** Build handoff (mpsc first, then
   `MsgRingSendFd`), listener-bound routing, per-tier backpressure, and the
   `net/listener.rs` ↔ `net/pool.rs` split. Rides on the Phase 3 allocators.

Phases 0–1 are safe mechanical refactors; Phase 2 earns the structure; Phases
3–5 are the audacious surface, each additive rather than invasive.

## JavaScript surface

Mirror the Rust seam so the package exports stay coherent. Today `index.js`
([index.js](../index.js)) merges the native binding with the TCP facade from
`tcp-transport.js`. Group the facades under `lib/` and add the fs adapter:

```js
// index.js (sketch)
const native = require('./native');
const tcp = require('./lib/tcp-transport')(native.UringTcpServer);
const fs  = require('./lib/fs-promises')(native.UringFs);   // NEW

module.exports = {
  ...native,
  createTcpServer: tcp.createTcpServer,
  IoUringTcpConnection: tcp.IoUringTcpConnection,
  IoUringTcpTransportServer: tcp.IoUringTcpTransportServer,
  promises: fs.promises,            // node:fs/promises-shaped surface
};
```

`lib/fs-promises.js` is the JS half of the promise bridge
([fs.md](./fs.md) §Decision-2): it holds the `Map<requestId,{resolve,reject}>`,
calls native `fsSubmit(...)`, and settles on the completion event. Keep it a
thin, auditable adapter; correlation and the worker live in Rust.

**Packaging note.** Moving `tcp-transport.js` and `zcrx-smoke.js` into `lib/`
changes the `package.json` `files` array and the `require` paths in `index.js`,
`bin/ferrings.js`, and the `test/` suite. It is a real (if mechanical) change to
the published layout — do it in its own commit, and update `files` to ship
`lib/` instead of the loose root scripts.
