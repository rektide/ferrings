# arch.glm2 / arch.gpt2 / arch.opus2 — comparison and final-draft plan

A comparison of the three v2 cross-synthesis documents —
[`arch.glm2.md`](./arch.glm2.md), [`arch.gpt2.md`](./arch.gpt2.md), and
[`arch.opus2.md`](./arch.opus2.md) — each written by a different LLM after the
three v1 apexes ([`arch.glm.md`](./arch.glm.md), [`arch.gpt.md`](./arch.gpt.md),
[`arch.opus.md`](./arch.opus.md)) were produced independently and then reviewed
by their peers. Everything in `.design/` is advisory, this included. The code,
the kernel, and measurement are authoritative; this doc earns its place by
identifying where the three v2 docs genuinely diverge, where each is strongest,
and what a final draft should take from each.

The headline: **the three v2 docs land on the same architecture.** The v1
disputes are all resolved in the same direction across all three syntheses.
There is one real architectural tension left (the recycle back-channel) and a
small number of framing/genre differences. This doc resolves the tension,
identifies the strongest contribution from each, and proposes a skeleton for
[`architecture.final.md`](./architecture.final.md) (to be written).

## The striking fact: convergence

All three v2 docs land on the **same spine**. Where the v1 docs differed on
stream primitives, zero-copy posture, finalizer mechanics, flavor/executor
orthogonality, and cancellation, the v2 docs agree:

- **Domain-blind, ring-count-aware runtime**; domains topology-blind. The
  honest replacement for `architecture.md`'s over-reaching "core is
  ring-count-blind," adopted by all three.
- **Five flavors** (compat/taskrun/sqpoll/zcrx/iopoll). gpt1's addition of
  `iopoll` is adopted universally.
- **Flavor↔executor coupling** derived from single-issuer semantics (opus1's
  correction). All three reject glm1's "N rings on M threads freely."
- **`ReadMulti`/`RecvMulti` for stream ingestion** (opus1's correction of
  glm1's `IOSQE_IO_LINK` chains). Linked chains demoted to bounded compound
  sequences.
- **`BufferLease` + generation guard + copy-on-pressure default** (gpt1's
  contract, opus1's pressure valve).
- **Cancellation first-class** (`AsyncCancel` by `request_id`; cancel/complete
  race from day one) — opus1's contribution, adopted wholesale.
- **Topology dissolution** (gpt1's split: handoff/routing in `domain/net`,
  resource accounting in `runtime/`).
- **Transparent acceleration + uniform fallback + conformance harness** — no
  silent monkey-patching of Node builtins.
- **gpt1's planes** (domains plug sideways into the runtime; only JS surfaces
  sit above it), gpt1's 8 invariants, opus1's 2 additions.
- **Try-big posture** with kill-criteria tables operationalized per bet.

There is no longer a "GLM position" vs "GPT position" vs "Opus position" on
the architecture. The spine is settled. What remains is one architectural
decision, several measurement-gated open questions, and the matter of which
doc's framing and concrete artifacts the final draft should inherit.

## The remaining tensions

There is **one genuine architectural tension** left, plus a framing difference
on the streaming taxonomy, plus measurement-gated open questions that survive
all three docs.

### Tension 1 (the big one): the recycle back-channel

This is the only place the three v2 docs actively disagree rather than
deferring. It is architecture-gating because recycle is on the zero-copy hot
path — its mechanism bounds how many JS Buffers can be outstanding.

| Doc | Position |
|---|---|
| [`arch.glm2.md`](./arch.glm2.md) | Recycle rides the command channel (eventfd+mpsc); explicitly flags this as "open architecture-gating question #1" and sketches a lock-free bid ring as the *contingency*. |
| [`arch.gpt2.md`](./arch.gpt2.md) | Same posture: command source is the recycle path; "lighter recycle queue drained by executor" is the fallback behind the same interface. |
| [`arch.opus2.md`](./arch.opus2.md) | **Decides.** Skips the command channel entirely; goes straight to a dedicated per-ring lock-free MPSC recycle ring. Explicitly self-corrects opus1's wrong instinct ("welding it onto the command path would bottleneck the zero-copy hot path. A dedicated recycle ring is the resolution of opus's own open question."). |

[`arch.opus2.md`](./arch.opus2.md) is the strongest here for three reasons:

1. **It makes a decision** instead of deferring. glm2/gpt2 treat the recycle
   path as a bold bet to attempt (command channel first, fall back if it
   bottlenecks). That is the try-big posture misapplied: recycle is not a bold
   bet, it is the hot path, and "try the slow thing first" here entrenches
   exactly the kind of design that has to be unwound.
2. **It ties the decision to the frequency profile of recycle.** Recycle writes
   are high-rate, fixed-size, allocation-free slot-id writes — nothing like a
   send/close command. Welding them onto the command channel inherits wakeup
   and batching costs designed for a different traffic class.
3. **It is the natural home for the generation-guard check.** The recycle ring
   is where stale-finalizer and double-release detection happens; making it a
   dedicated structure makes the BufferLease safety story mechanical rather
   than aspirational.

**Resolution adopted for the final draft:** the dedicated per-ring recycle
ring (opus2). Treat it as a *derived consequence* of the BufferLease +
generation design, not as an open bet. The kill-criterion is "does it add a
tick of recycle latency under load," at which point fuse the recycle into the
CQ drain inline — but start with the dedicated ring, not the command channel.

### Tension 2 (framing, not architecture): the streaming taxonomy

All three v2 docs agree that multishot ingestion and windowed `IO_LINK` serve
different purposes. They differ on how cleanly they name the distinction:

- [`arch.glm2.md`](./arch.glm2.md) and [`arch.gpt2.md`](./arch.gpt2.md):
  multishot for ingestion, windowed `IO_LINK` for compound ops — correct, but
  presented as two items in a list, leaving the reader to infer why they are
  different jobs.
- [`arch.opus2.md`](./arch.opus2.md) **Advance 1**: "they are two mechanisms
  because they are two jobs" — *byte ingestion* (multishot, demand-driven,
  indefinite length, flow control is buffer availability) vs *ordered op
  sequences* (windowed link, bounded, fail-the-rest semantics match the
  operation). Explicitly names the conflation that produced three different
  wrong v1 answers (unbounded chains, windowed chains, multishot-for-
  everything).

**Resolution adopted for the final draft:** adopt opus2's "two jobs" framing
verbatim. It is the cleanest pedagogical statement and prevents the muddle
from recurring in downstream design discussions.

### Tension 3 (genre, not content): overall narrative shape

The three v2 docs are three different *genres*, each legible as a different
kind of artifact:

- [`arch.glm2.md`](./arch.glm2.md) is **comprehensive and tabular** — best as
  a reference document. Longest (540 lines), most detailed module breakdown,
  most complete tables.
- [`arch.gpt2.md`](./arch.gpt2.md) is **balanced and verdict-driven** — best
  as a decision record. Most even-handed about attribution, cleanest verdict
  structure.
- [`arch.opus2.md`](./arch.opus2.md) is **decisive and narrative** — best as
  "the architecture, explained." Cleanest narrative arc, densest code
  grounding, explicit self-correction.

The final draft has to pick a genre (or explicitly be multiple documents).
Recommendation: a single narrative architecture doc in the opus2 genre, with
the glm2 tables and gpt2 substrate-integration inlined as structural sections
rather than presented as comparison matrices.

### What survives all three docs (measurement-gated, not architectural)

These remain open in all three v2 docs and are not resolvable by synthesis —
they require building and measuring:

- Does `taskrun` default match-or-beat the blocking driver on the existing TCP
  fast path? (The one bet that could undermine the shipping product; measured
  first as the Phase-2 kill-criterion gate.)
- Mixed-flavor executors: group internally by wait-discipline class, or forbid?
- Does `worker_thread`-backed execution respect single-issuer cleanly across
  the worker boundary (registered buffers, fixed-file tables)?
- Does priority need CPU scheduling (`nice`/`SCHED_BATCH`/cgroups) atop ring
  isolation, or is ring+budget+executor isolation sufficient?
- Does `ReadMulti` mis-order or over-read past `highWaterMark` uncontrollably
  on real filesystems?

These are the kill-criteria of the bold bets, not architecture disputes.

## Where each v2 doc is strongest

The three v2 docs are closer to each other than any of them is to its v1
counterpart, but each still has a distinct center of gravity. The final draft
should pull each one's strongest contribution rather than averaging.

### [`arch.opus2.md`](./arch.opus2.md) — strongest on mechanism and narrative

- **Advance 1** (two streaming mechanisms, two jobs) — the cleanest conceptual
  contribution in the corpus. Names the conflation that produced three wrong
  v1 answers and resolves it pedagogically.
- **Advance 2** (dedicated recycle ring, generation guard made mechanical) —
  the only place a v2 doc actually advances past its v1 counterpart. opus2
  explicitly flags and fixes opus1's wrong recycle instinct; that is the mark
  of a synthesis that actually synthesized rather than averaged.
- **Advance 3** (executor placement by wait-discipline class) — the hardest
  form of the flavor↔executor derivation, stated as a placement rule.
- **Cleanest attribution**: "gpt is closest single source; opus supplies the
  three corrections; glm supplies the testable invariant." Honest and short.
- **The unifying-mechanism ASCII diagram** (ingestion → `Completion` → bus →
  JS handle map, with `release`/`cancel` flowing back through the recycle
  ring). The single best visualization of the runtime's data flow in the
  corpus.
- **Densest code-line grounding** per claim.
- **Self-correcting**: the doc that most clearly identifies where its v1
  predecessor was wrong and corrects it.

### [`arch.glm2.md`](./arch.glm2.md) — strongest on concrete artifacts

- **The pseudo-Rust `Domain` trait** with all hooks
  (`NAME`/`tag_range`/`arm_sources`/`drain_commands`/`dispatch`/`cancel`/
  `maintain`/`shutdown`/`fallback`) — the most implementable trait shape in
  any of the six docs.
- **The 10-invariant set** (gpt1's 8 + opus1's 2), explicitly enumerated and
  attributed. The most complete statement of what must not regress.
- **The kill-criteria table** — most rows, most operational, with required-
  reporting column merged in.
- **The flavor table** — most complete per-flavor breakdown including optional
  flags (`coop_taskrun`/`taskrun_flag`/`no_sqarray`) and their setup anchors.
- **The layering/module breakdown** — most concrete `src/` tree with module
  responsibilities inline. The best answer to "where does this code live."
- **The four-JS-handle-shape table** over the one Bus, with examples per row.
- **The pressure-policy enum table** (pause/shed/copy-on-pressure/fail) with
  per-policy fit annotations.

### [`arch.gpt2.md`](./arch.gpt2.md) — strongest on substrate integration and edges

- **The "central substrate" framing** — explicitly names that streaming +
  zero-copy + command sources + backpressure are *one subsystem*, and
  structures the doc around it. The best section organization for explaining
  why these four concerns are inseparable.
- **The backpressure table** — every bounded edge enumerated with policies
  (ring slots, SQ/CQ depth, command source, handoff, JS completion queue,
  stream demand). Most complete in the corpus.
- **The fs domain op list** — most concrete fs surface with explicit opcode
  assignments and fallback op list.
- **The observability-as-runtime-API list** — most complete diagnostics
  surface, including cancellation-race counters, recycle latency, handoff
  latency, copy-on-pressure-by-reason disaggregation.
- **The "Ground Truth From The Code" table** — best fact-grounding per claim,
  with each fact anchored to a code location and paired with its architectural
  consequence.
- **The expanded command-source ingress list** — makes explicit that the
  command source now carries sends, recycles, cancels, handoff fallback, and
  diagnostics, making its capacity a runtime hot-path design concern.
- **Most balanced verdict** — the only doc that states each predecessor's weak
  point as plainly as its strong point.

## Plan for the final draft

The final draft should be **one document** (not three) that adopts opus2's
narrative genre and pulls the strongest concrete artifacts from glm2 and gpt2
as structural sections. Specifically:

1. **State the convergent architecture tightly** — borrow opus2's "convergent
   architecture, stated tightly" section. It is already the right shape.
2. **Adopt opus2's three Advances as the spine**:
   - Advance 1: two streaming mechanisms, two jobs (the pedagogical frame).
   - Advance 2: BufferLease + generation + dedicated recycle ring (the
     derived-consequence resolution of the recycle tension).
   - Advance 3: executor placement by wait-discipline class (the hardest form
     of the flavor↔executor derivation).
3. **Pull glm2's concrete artifacts**:
   - The pseudo-Rust `Domain` trait.
   - The 10-invariant set.
   - The flavor table with optional flags.
   - The layering tree with module responsibilities.
   - The kill-criteria table (most complete).
4. **Pull gpt2's edge tables and substrate framing**:
   - The "central substrate" section header and framing.
   - The backpressure table (every bounded edge).
   - The observability-as-runtime-API list.
   - The fs domain op list.
   - The "Ground Truth From The Code" table.
5. **Resolve the recycle tension decisively** in favor of opus2's dedicated
   ring, framed as a derived consequence of BufferLease + generation (not as
   an open bet).
6. **Use opus2's "two jobs" streaming taxonomy** as the pedagogical frame for
   the central substrate section.
7. **Keep the kill-criteria table** (glm2's, the most complete) and the
   **vertical-cut attack plan** (gpt1's, which all three v2 docs endorse).

### Suggested structure for `architecture.final.md`

```text
1.  Thesis (one paragraph — all three agree)
2.  The convergent architecture, stated tightly (opus2)
3.  Ground truth from the code (gpt2's table)
4.  The five axes (gpt1's framing, refined by all)
      - Runtime
      - Executor (opus2's placement rule)
      - Ring (5 flavors — glm2's table)
      - Domain (glm2's pseudo-Rust trait)
      - JS Handle
5.  The central substrate (gpt2's framing + opus2's two-mechanism taxonomy)
      - Ingestion: multishot (Advance 1a — byte ingestion)
      - Ordered sequences: windowed IO_LINK (Advance 1b — op sequences)
      - BufferLease + generation + recycle ring (Advance 2)
      - Copy-on-pressure (opus1's default)
      - Command source (gpt2's expanded ingress list)
      - Backpressure table (gpt2)
6.  Cancellation, woven through the lifecycle (opus2's composition with
    generations)
7.  Completion Bus + JS handles (gpt1's contract, glm2's 4-shape table)
8.  Transparent acceleration + uniform fallback (opus1 framing + gpt1 rigor)
9.  Topology dissolution (gpt1, agreed by all)
10. Observability as runtime API (gpt2's list)
11. Node surface strategy (gpt1's 3-layer, no monkey-patching)
12. Source shape (glm2's module tree, opus2's recycle.rs/cancel.rs added)
13. Invariants (glm2's 10)
14. Roadmap with kill-criteria (glm2's table + gpt1's vertical cuts)
15. Open questions (the measurement-gated ones that survive)
16. Relationship to the corpus
```

## The one decision to make before drafting

**Should the recycle ring be a bold bet (kill-criterion: "does it add a tick
of recycle latency under load") or a derived consequence (it follows from
BufferLease + generation, full stop)?**

- [`arch.opus2.md`](./arch.opus2.md) treats it as **derived** — it falls out
  of the frequency profile of recycle (high-rate, fixed-size slot-id writes
  have nothing in common with send/close commands) and from the generation-
  guard safety requirement.
- [`arch.glm2.md`](./arch.glm2.md) and [`arch.gpt2.md`](./arch.gpt2.md) treat
  it as a **bet** — try the command channel first, fall back to a lighter
  queue if it bottlenecks.

**Recommendation: derived.** Three reasons:

1. The try-big posture exists to front-load *audacious destination-shaping
   bets* (modern flavor default, zero-copy `Buffer`, `MsgRingSendFd`
   handoff). The recycle back-channel is not audacious — it is a hot-path
   plumbing decision where the "safe" default (command channel) is genuinely
   the wrong shape, not merely an unproven one.
2. Treating it as a bold bet inverts the cost of unwinding. If you build
   command-channel-recycle first and it bottlenecks, the unwind touches the
   BufferLease contract, the finalizer wiring, and the command source
   abstraction — exactly the kind of entrenchment try-big exists to avoid.
3. The dedicated recycle ring is the natural home for the generation guard,
   which is already a derived consequence of BufferLease + finalizer-thread
   safety. Building the structure that makes the guard mechanical is the
   same work as building the recycle ring; they are one subsystem.

This is the one place a human should sign off before the final draft commits.
Every other architectural dispute across the six docs is either resolved
identically by all three v2 syntheses, or is measurement-gated and thus
deferred to kill-criteria.

## Cross-references

- [`arch.glm2.md`](./arch.glm2.md), [`arch.gpt2.md`](./arch.gpt2.md),
  [`arch.opus2.md`](./arch.opus2.md) — the three v2 cross-syntheses this doc
  compares.
- [`arch.glm.md`](./arch.glm.md), [`arch.gpt.md`](./arch.gpt.md),
  [`arch.opus.md`](./arch.opus.md) — the three v1 apexes the v2 docs
  synthesize.
- [`architecture.md`](./architecture.md) — the original apex; the tidy-refactor
  baseline all three bold docs reached past.
- [`arch-review.glm.md`](./arch-review.glm.md) — the v1 critique that
  motivated the bold docs; this doc is its v2 analog.
- [`multi-ring.md`](./multi-ring.md), [`fs.md`](./fs.md),
  [`alloc.md`](./alloc.md) — the reference substrate.
- [`structure.md`](./structure.md) — the source tree (needs revision against
  the final draft's layering).
