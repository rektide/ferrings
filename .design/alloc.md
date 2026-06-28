# Allocation gaps in the ferrings fast path

A survey of per-operation memory allocations on the TCP/HTTP io_uring workers,
focused on what fires on every event loop tick, every recv, every send, and
every event delivered to JavaScript. The goal is to name the cheap wins, the
structural costs, and the places where the scaffolding for low-allocation
already exists so further work targets the real gaps.

References are to `src/uring.rs` unless another file is named.

## What is already pre-allocated

The slab-style pre-declaration scaffolding is in place for both directions.

- **Receive slots**: provided buffer ring (`ProvidedBufferRing`,
  [src/uring.rs:1461](../src/uring.rs#L1461)). Mmap'd once at setup, divided
  into fixed-size slots, registered with `IORING_REGISTER_PBUF_RING`. Each recv
  completion borrows a slot via `buffer_select`; after the bytes are consumed
  the slot is returned with `recycle(bid)`
  ([src/uring.rs:1764](../src/uring.rs#L1764)). No per-recv heap allocation
  for the slot itself. Falls back to legacy `IORING_REGISTER_BUFFERS` +
  `PROVIDE_BUFFERS` (`LegacyProvidedBuffers`,
  [src/uring.rs:1605](../src/uring.rs#L1605)) when the kernel rejects the
  buffer ring.
- **Send slots**: registered buffers (`FixedSendBufferPool`,
  [src/uring.rs:1391](../src/uring.rs#L1391)). One contiguous `Vec<u8>` carved
  into `sendBufferCount` slots of `sendBufferSize`, registered with
  `register_buffers`. A freelist hands slots out per send
  ([src/uring.rs:1421](../src/uring.rs#L1421)) and reclaims them on completion.
  Selected per-SQE via `sqe.buf_index` + `RECVSEND_FIXED_BUF` ioprio bit
  (`set_send_fixed_buffer`, [src/uring.rs:5190](../src/uring.rs#L5190)). Gated
  by `use_registered_send_buffer`, optional, and probed at startup
  (`probe_registered_send_buffer`, [src/uring.rs:2166](../src/uring.rs#L2166)).
- **Event batch buffer**: `Vec::with_capacity(event_batch_size)` hoisted in
  `TcpEventEmitter` ([src/uring.rs:1315](../src/uring.rs#L1315)), reused via
  `mem::take` + rebuild on flush. Not re-allocated per event.
- **eventfd read target**: `Box<u64>` reused across every command wakeup
  ([src/uring.rs:3859](../src/uring.rs#L3859)).

The gaps below are allocations layered on top of these slabs.

## Gap 1 — completion drain reallocates every loop tick

**Where**: the main event loop in every worker variant collects the
completion queue into a fresh `Vec` before dispatching:

- `run_tcp_worker_inner`, [src/uring.rs:3913](../src/uring.rs#L3913)
- `run_worker_inner`, [src/uring.rs:3088](../src/uring.rs#L3088)
- plus the echo and zcrx variants.

```rust
let completions: Vec<_> = ring
    .completion()
    .map(|cqe| (cqe.user_data(), cqe.result(), cqe.flags()))
    .collect();
```

**What allocates**: one `Vec` per loop iteration. Under load it grows to fit
the CQE batch (up to the queue depth); when idle `collect()` may still produce
a capacity-zero Vec depending on the iterator's `size_hint`. This is the
highest-frequency allocation in the system: it fires once per
`wait_for_completions` wake, which fires every loop tick whether or not work
arrived.

**Why it is there**: the dispatch handlers take `&mut Ring` (to push new SQEs
for the next round of accept/recv/send), and borrowing `ring.completion()`
immutably at the same time would conflict. Collecting first ends the immutable
borrow, then the handlers run.

**Impact**: at the README's TCP facade figure of ~7.5k req/s with batching,
this is a few thousand allocs per second of `(u64, i32, u32)` tuples — small,
but continuous, and pure overhead because the capacity is thrown away each
tick.

**Path forward**:

1. Hoist a reusable `Vec<(u64, i32, u32)>` above the `while !shutdown` loop.
   Each tick: `scratch.clear(); scratch.extend(ring.completion().map(...));`
   then dispatch over `&scratch`. Keeps the immutable-borrow boundary, kills
   the realloc. Capacity stabilizes at the steady-state CQE batch size after
   the first few ticks.
2. Apply the same change to all five worker variants (`run_worker_inner`,
   `run_tcp_worker_inner`, `run_tcp_echo_worker_inner`, and the two zcrx
   variants). They share the pattern; a small helper or a scratch struct field
   keeps them consistent.
3. Optional: if `ring.completion()` ever exposes a useful `len()` hint
   (entries available), pre-reserve once. Not necessary; `clear()` retains
   capacity.

This is the cheapest, safest change in the list and should go first.

## Gap 2 — `event_type` String per event

**Where**: every `TcpEvent` construction site:

- data: [src/uring.rs:4877](../src/uring.rs#L4877), [src/uring.rs:4680](../src/uring.rs#L4680)
- close: [src/uring.rs:5253](../src/uring.rs#L5253), [src/uring.rs:5289](../src/uring.rs#L5289)
- connect: [src/uring.rs:4426](../src/uring.rs#L4426), [src/uring.rs:4487](../src/uring.rs#L4487)

```rust
context.event_emitter.emit(TcpEvent {
    event_type: "data".to_string(),
    ...
})?;
```

**What allocates**: a heap `String` per event for a fixed four-value
vocabulary (`data`, `close`, `connect`, ...). Every recv, every connection
close, every accept.

**Why it is there**: `TcpEvent` is a `#[napi(object)]` struct whose
`event_type` field is `String`, so napi materializes a JS string from it on
every call. The literal-to-String promotion is the obvious way to satisfy the
field type.

**Impact**: one heap allocation per delivered event. On the data path that is
once per recv completion, so it scales with packet rate. The bytes are tiny
but the allocator traffic is real, and it is pure waste — the value is one of
a handful of constants.

**Path forward**:

1. Preferred: change `event_type` to a numeric discriminator (a `u8` or a
   `#[napi] enum`) and resolve the string in JS. Removes the Rust-side
   allocation entirely; the JS side already does string comparisons today, so
   switching to a small int dispatch is at least as fast and often faster.
   This is a breaking change to the `TcpEvent` shape, which is acceptable at
   0.x but should land as a documented minor bump.
2. Lower-risk: keep `event_type: String` on the wire but intern via a thread-local
   cache of the handful of literals. Still allocates a napi-owned JS string
   per call (napi copies the bytes), so this only saves the Rust `String` heap
   alloc, not the JS materialization. Marginal.
3. Do not leak `&'static str` into a `String` to avoid the alloc — napi's
   `String` conversion still copies into a JS-owned buffer, so a leaked
   literal does not help the boundary.

Option 1 is the right shape. Pair it with a small JS-side `EVENT_TYPE` map so
consumers of the facade can keep their `event.eventType === 'data'` code.

## Gap 3 — recv bytes copied into a fresh Vec for JS

**Where**: `consume_recv` allocates the outgoing payload
([src/uring.rs:1714](../src/uring.rs#L1714)):

```rust
let mut data = Vec::with_capacity(len);
self.visit_recv(ring, bid, len, use_recv_bundle, stats, |chunk| {
    data.extend_from_slice(chunk);
})?;
```

and the result is wrapped for JS at the call site
([src/uring.rs:4883](../src/uring.rs#L4883)):

```rust
data: Some(Buffer::from(data)),
```

**What allocates**: one `Vec` of capacity `len` per recv, filled by memcpy
from the provided-buffer-ring slot(s). `Buffer::from(Vec)` then adopts the
Vec's allocation rather than re-copying, so this is a single allocation plus
the copy — not two. For recv-bundle the visitor loop concatenates multiple
slots into the same Vec before wrapping.

**Why it is there**: provided-buffer-ring slots are recycled back to the
kernel (`recycle(bid)` inside `visit_recv`, [src/uring.rs:1757](../src/uring.rs#L1757)
and [1764](../src/uring.rs#L1764)). The bytes must leave the ring before
recycle, and JS needs owned bytes that outlive the worker tick. A copy is
inherent to handing owned data across the boundary under this buffer model.

**Impact**: one allocation + one memcpy per data event, scaling with packet
count. For recv-bundle it is one allocation per bundle rather than per slot,
which already amortizes well when bundle mode is on.

**Path forward**:

1. Accept the cost on the default path; it is the price of the JS boundary
   under provided-buffer-ring recv. Recv-bundle already reduces the
   allocation count when enabled. Document it.
2. Reusable recv-side freelist: keep a pool of `Vec<u8>` sized to
   `bufferSize`, hand one out as the `Buffer` backing store, and reclaim it
   when JS releases the buffer. This requires a finalizer callback on the JS
   side to return the Vec to the pool — doable with napi but fiddly, and a
   held buffer past recycle still costs you. Likely not worth it until
   measurements show it dominates.
3. True zero-copy to JS: hand JS a `Buffer` backed directly by the mmap'd
   provided-buffer-ring region and defer `recycle` until the buffer is
   finalized. This is the only path that removes the copy outright, and it is
   invasive — JS code can hold a buffer across many ticks, pinning a ring
   slot, and the slot count is bounded by `bufferCount`. Reserve this for a
   follow-up if a measured workload justifies it.
4. Fixed-buffer recv (`RECV` + `buf_index`, the receive analogue of the
   registered send buffer) is a different model: pre-registered, owned
   buffers that are not recycled per op. The `RECVSEND_FIXED_BUF` constant
   comment at [src/uring.rs:50](../src/uring.rs#L50) mentions RECV, but the
   current recv path uses provided-buffer-ring multishot exclusively. Adding
   a fixed-buffer recv mode is a larger design change and trades the
   multishot/provided-buffer benefit for owned-buffer semantics.

This gap is structural. Flag it, lean on recv-bundle, and treat #3 as a
research item rather than a near-term task.

## Gap 4 — send data crosses the boundary twice, fixed pool adds a copy

**Where**: the send path touches the payload up to three times.

1. napi boundary: JS `Buffer` → `Vec<u8>` in `lib.rs`
   ([src/lib.rs:455](../src/lib.rs#L455), `Vec::<u8>::from(data)`).
2. Worker queueing: `Vec<u8>` → `Arc<[u8]>` in `queue_tcp_send`
   ([src/uring.rs:5105](../src/uring.rs#L5105) and
   [5109](../src/uring.rs#L5109), `TcpSendData::Heap(Arc::<[u8]>::from(data))`).
3. When a fixed slot is available and `use_registered_send_buffer` (or
   `use_zero_copy_send`) is on, the bytes are copied a third time into the
   pool slot (`FixedSendBufferPool::alloc` → `copy_from_slice`,
   [src/uring.rs:1428](../src/uring.rs#L1428)), and the `Arc<[u8]>` /
   earlier `Vec` is dropped.

**What allocates**: at minimum one allocation at the napi boundary (the
`Vec`). The `Arc<[u8]>` is a second allocation when the heap path is taken.
For payloads larger than `sendBufferSize` the fixed pool always misses, so
the heap `Arc<[u8]>` path is mandatory regardless of config.

**Why it is there**: the JS `Buffer` must cross into Rust-owned memory; napi
produces a `Vec`. The `Arc<[u8]>` exists because a pending send can outlive
the originating command and may be referenced by an in-flight SQE while a
follow-up is queued. The fixed-pool copy exists because the registered-buffer
model requires the bytes to live in a pre-registered slab the kernel already
pinned.

**Impact**: the fixed-buffer path does not avoid the JS-boundary copy — it
adds one. Its win is entirely on the kernel side: `SEND_ZC` with a registered
buffer skips per-op `get_user_pages` page-pinning, which is the real cost for
zero-copy send throughput. This is correct and worth keeping, but the framing
matters: "registered send buffer" reduces kernel work, not user-space copies.

**Path forward**:

1. For the non-fixed (heap) path, collapse the double allocation by accepting
   the `Vec<u8>` directly into `TcpSendData::Heap` and only converting to
   `Arc<[u8]>` when a second reference is actually needed (e.g., when the
   send is queued behind an in-flight send and must be retained). Today the
   `Arc` is created unconditionally; making it lazy removes one allocation on
   the common "send and complete immediately" path.
2. Consider an enum variant that owns the napi `Buffer` directly (via
   `Buffer::into_value` / a borrowed slice) to skip the `Vec` copy when the
   send is submitted before the JS call returns. This couples the send
   lifetime to the napi `Env` and is more involved; worth measuring before
   committing.
3. Keep the fixed-pool copy as-is — it is load-bearing for the kernel-side
   win. Document explicitly in user-facing material that fixed send buffers
   are about kernel page-pinning, not user-space zero-copy, so the cost is
   not mistaken for a bug.

## Gap 5 — `peer_info` String churn per accepted connection

**Where**: `peer_info` ([src/uring.rs:6349](../src/uring.rs#L6349)) builds
several `String`s per accept:

```rust
let address = ip.to_string();
Some(PeerInfo {
    formatted: format!("{address}:{port}"),
    address,
    family: "IPv4".to_string(),
    port,
})
```

Called from `peer_event_fields` ([src/uring.rs:6337](../src/uring.rs#L6337))
on every `connect` event ([src/uring.rs:4424](../src/uring.rs#L4424)).

**What allocates**: `ip.to_string()`, `format!("{address}:{port}")`, and a
`"IPv4"`/`"IPv6"` literal-to-String per accepted connection. For IPv6 the
formatted string also includes brackets.

**Why it is there**: the `TcpEvent.remoteAddr` / `remoteAddress` /
`remoteFamily` fields are populated eagerly so JS receives them alongside the
connect notification.

**Impact**: per-connection, not per-packet, so much lower frequency than the
gaps above. But the cost is entirely paid upfront whether or not the JS
application ever reads `remoteAddress`. At high connection churn (short-lived
connections, the regime ferrings is built for) it adds up.

**Path forward**:

1. Defer peer resolution until JS asks. Drop the eager fields from the
   `connect` event and expose a `peerAddress(connectionId)` query the
   application can call on demand. Removes the allocation entirely for
   applications that do not need it; costs a `getpeername` syscall for those
   that do (called once, lazily).
2. Cheaper variant: keep the fields but cache the `"IPv4"` / `"IPv6"` family
   strings as `&'static str` and let napi copy them at the boundary. Saves
   the Rust heap alloc for the family string; the address formatting still
   allocates. Half-measure.
3. Format the address into a small reusable stack buffer
   (`arrayvec`-style, no heap) and hand napi a slice; napi still copies into
   a JS string, but no Rust heap allocation. Bounds the address length to a
   reasonable max (INET6_ADDRSTRLEN + brackets + port).

Option 1 is cleanest and aligns with a "pay for what you use" fast path.

## Prioritization

- **Gap 1** (completion drain Vec): cheapest, highest-frequency, pure win.
  Do first. Mechanical change across the worker variants.
- **Gap 2** (`event_type` String): cheap, per-event, breaking change to the
  event shape. Land alongside any other `TcpEvent` API revision.
- **Gap 5** (`peer_info` per accept): cheap-ish, per-connection. Good
  follow-up after Gap 1/2.
- **Gap 4** (send double-alloc): the lazy-`Arc` refactor is moderate effort
  with a real payoff on the send hot path; worth doing after measurement.
- **Gap 3** (recv copy to JS): structural. Lean on recv-bundle, document the
  cost, and treat direct-mmap zero-copy as a research item gated on a
  measured workload.

## Measurement notes

Before chasing any of these past Gap 1, capture a baseline with the existing
benchmark harness under `benchmark/` and re-run after each change. Useful
signals already exposed via `ServerInfo`: `recvCopyBytes`, `zeroCopySend*`,
`registeredSend*`, `fixedSendBufferMiss*`, queue drops. Allocator traffic
itself is best measured externally (`perf stat -e minor-faults`,
`/usr/bin/time -v` max-resident, or a `jemalloc` stats build) since the
counters do not currently track Rust-side allocations.
