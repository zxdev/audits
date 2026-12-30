# Prompt — roadmap document (house style)

Produce a **roadmap document** in the house style: the plan *across* an area over time —
what exists, what's missing, what to build next and why, in what order, and how the pieces
compose. A roadmap is breadth + sequence + rationale; it **spawns scopes** (one per buildable
item) and links down to them. Its home matches its span: one system's roadmap is
that repo's `docs/roadmap.md`; one spanning several repos is `docs/roadmaps/<AREA>/` in the repo that
owns the area. It is the parent of the [D2-scope](D2-scope.md)s it
commissions, each in the `docs/design/` of the repo it builds.

Substitute throughout: `<AREA>` (the repo, product, or capability family being planned),
`<BASE>` (what exists today), and `<SIBLINGS>` (the family members in play).

## 0. Scope vs roadmap — know which you are writing

- A **scope** is *one buildable unit, deep*: its single capability, boundary, API, tests. It
  becomes a repo.
- A **roadmap** is *many units, over time*: the base, the gap, the order, the dependencies, the
  deferrals. It becomes a plan that commissions scopes.

If the thing is one unit → write a [scope](D2-scope.md). If it's the plan across several
units → write a roadmap, and let it spawn a scope per item. A roadmap that describes only one
thing is a scope wearing the wrong title; a scope that lists five things is a roadmap in
disguise. Pick the right one.

## 1. Start from the base — honestly

Open with `<BASE>`: what already exists, stated plainly (shipped libs, current capability,
known limits). Then the **invariant and its corollary** — the property of the base that
*constrains what is even worth building*. (In a family of generators and detectors: "every single-edit fuzzer
round-trips through the one detector at distance 1, therefore single-edit work is generation-only and adds
nothing to detection" — that one corollary reprioritised the whole roadmap.) Find yours; it is
the sharpest prioritisation tool you have.

## 2. The gap — a matrix, and the unifying property

Lay the missing capabilities in a **table** (item × the dimensions that matter — generated?
detected? who needs it?). Then state the **unifying property**: the single insight that explains
*why* the whole set is missed ("everything missed is either > k edits or not-an-edit-at-all").
The matrix is the evidence; the unifying property is the finding — a roadmap without one is a
backlog, not a plan.

## 3. Classify every item — build, compose, or external

Sort each gap item into what it actually *is*, because that decides how it gets built:

- **New module** — a standalone Go sibling (gets its own scope + repo).
- **Component / mode** — an opt-in addition to an existing lib (gets an extension scope).
- **Composition** — wiring already-built `<SIBLINGS>` at the consumer (gets an integration
  scope, no new repo).
- **External process** — networked/enrichment/opinionated stage that lives *outside* the libs
  (named to keep the boundary explicit; not lib work).

This table is the roadmap's spine: it turns "things we want" into "things of a known shape."

## 4. Strategy — the governing principle

State the principle that decides **build vs. compose**. The house one: *small single-capability
zero-dependency libraries, composed at the consumer* — so the answer to "we miss X" is usually a
second narrow lib wired alongside, not a bigger existing one. Name your principle explicitly;
every ranking and phase below should be derivable from it.

## 5. The work — ranked, with the paired concern

The buildable items, **ranked by value × dependency**, recommendation-first (say what to build,
not a menu). For this house, carry the **symmetry**: name each item's counterpart — a generator
names the detector that recovers its output, a producer names its consumer — so the pairing is a
build contract, not an afterthought. A `diff/`-style round-trip per pair is the coverage ledger.

## 6. Build order — phased and dependency-aware

Numbered phases, each independently valuable (you get something at every step, not only at the
end). Call out **dependencies** with their reason ("the confusable-character table before the weighted distance, because
the distance uses it") and what can run in **parallel**. Lead with the
cheapest high-value move. If a phase bounds coverage or defers a class, say so — no silent gaps.

## 7. Beyond / deferred — explicit non-now

The further ideas and the **boundary**: what is deliberately not now (with a why), and what is a
*consumer's* job or an external process (out of the libs). "Beyond n-grams", "networked
enrichment stays consumer-side" — this section is where the roadmap states its own edges so the
edges don't get crossed by accident.

## 8. Spawn the scopes

Close with a **Scope documents** section: each ready-to-build item links to its
[scope](D2-scope.md), grouped by flavour (new module / extension / composition), with the
one-line build order across them. The roadmap is the index; the scopes are the specs; the order
is the plan. Items not yet ripe get a line, not a scope — a roadmap may point past what's scoped.

## 9. Validate the roadmap before it lands

- Base stated honestly, with the invariant/corollary that constrains the work?
- Gap laid as a matrix **and** reduced to a unifying property (an insight, not a list)?
- Every item classified (module / component / composition / external process)?
- The build-vs-compose principle stated, and every ranking derivable from it?
- Order dependency-correct, cheapest-high-value first, parallelism called out?
- Deferred items each carry a why; the external/consumer boundary named?
- Each ripe item has (or links to) a scope; the symmetry counterpart named for each?

Fail any → fix before it drives work. A roadmap that passes is one a reader can build *from*,
in order, without re-deriving the plan.

## Commission the work as issues

A roadmap doesn't only spawn scope docs — it **commissions issues**: each ripe item becomes a
`type:feature` or `type:scope` issue under a `tracker:epic`, and (for a family) they collect on
that family's Project board. The roadmap doc is the index and the *why*; the issues are the
tracked work and the *where-it-is-now*. Deferred items stay lines in the doc until ripe, then
get an issue. Every PR advancing the roadmap closes ≥1 of them. (Issue vocabulary: [conventions §8](conventions.md#8-issues).)

---

*Where this sits:* the top of the design funnel — **roadmap** (this) → [scope](D2-scope.md)
per item → [scaffold](D3-scaffold.md) per module → build. Lives where its span puts it (above);
its scopes live in the repos they build.
