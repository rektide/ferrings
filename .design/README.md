# ferrings design corpus

Design docs for taking ferrings from a focused TCP/HTTP `io_uring` transport to
a comprehensive, multi-ring `io_uring` system for Node.js with socket and
filesystem domains.

Read in this order:

1. **[architecture.md](./architecture.md)** — apex. The synthesis: the changed
   mandate, the six-layer model, the three unifying abstractions (ring/worker/
   domain; op-tag/token/registry; sources/sinks), the cross-cutting resource
   managers, and the phased roadmap. The only doc that commits to decisions.
2. **[structure.md](./structure.md)** — the concrete source/repo tree, what each
   module owns, where today's `src/uring.rs` + `src/lib.rs` code moves, the
   dependency rules, and the file-level migration sequencing.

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
