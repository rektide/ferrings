# ferrings design corpus

Design docs for taking ferrings from a focused TCP/HTTP `io_uring` transport to
an `io_uring` runtime for Node.js with socket, filesystem, and future I/O
domains.

Read in this order:

1. **[arch.gptf.md](./arch.gptf.md)** — final synthesis. The
   target architecture: a domain-blind, ring-count-aware runtime; flavor-coupled
   executors; multishot streaming; BufferLease with a dedicated recycle ring;
   cancellation; transparent fallback; observability; source shape; invariants;
   roadmap; and kill criteria.
2. **[architecture.md](./architecture.md)** — original apex. The earlier tidy
   refactor synthesis: six-layer model, ring/worker/domain split, op-tag/token/
   registry, sources/sinks, resource managers, and phased roadmap. Useful design
   history, but superseded by the final runtime architecture above.
3. **[structure.md](./structure.md)** — the concrete source/repo tree, what each
   module owns, where today's `src/uring.rs` + `src/lib.rs` code moves, the
   dependency rules, and the file-level migration sequencing. This reflects the
   older apex and should be revised against `arch.gptf.md`.

Reference material (≈75 % fact-finding, ≈25 % non-binding direction). Read the
one for the subsystem you are touching:

- **[multi-ring.md](./multi-ring.md)** — ring topology: management/priority/
  failure isolation, connection handoff (`MsgRingSendFd` vs mpsc), routing,
  backpressure, BGID/memlock/stats as per-process resources.
- **[fs.md](./fs.md)** — the filesystem domain: io_uring file opcodes vs the
  `fs/promises` surface, the request registry, the Promise bridge, statx→Stats,
  and which ops fall back to plain syscalls.
- **[alloc.md](./alloc.md)** — per-ring allocation gaps in the fast path; a
  precondition for scaling ring count and request rate, not a phase-2 nicety.
