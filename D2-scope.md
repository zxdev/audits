# Prompt — scope document (house style)

Produce a **scope document** in the house style: the design that precedes a repo or a
feature, specifying the **smallest real capability** and — just as load-bearing — the
**boundary** of what it refuses to do. A scope is not a spec of everything it could be; it is a
spec of the one thing it *is*, the things it deliberately *is not*, and how it composes with
its siblings. It lives in the repo it builds, at `docs/design/scope.md` (`docs/design/<NAME>-scope.md` where a repo holds several, as an extension does), while the work
is in flight, and is folded into `architecture.md` as the system lands. A new module's scope is the new repo's first commit, and
[scaffold](D3-scaffold.md) builds the repo around it (scope → scaffold → build).

Substitute throughout: `<NAME>` (the library/component/feature name), `<ONE-LINE WHAT-IT-IS>`,
and `<SIBLINGS>` (the family members it complements or composes — e.g. a generator and the detector that recovers its output).

**Three flavours** — the section set flexes to which one you are scoping:
- **New module** — a standalone Go sibling in its own repo (full skeleton below).
  *e.g. a new normaliser beside an existing detector.*
- **Library extension** — opt-in modes on a shipped lib; lead with "core untouched", scope each
  addition as an API-stable constructor/method/Option. *e.g. new detection modes on a shipped detector.*
- **Composition** — a consumer recipe wiring existing libs; no new repo, an integration table
  instead of an `API` block. *e.g. a detection pipeline built from several of the libraries.*

## 0. Before you write — pin the capability and the boundary

Four one-liners, settled before prose:

- **The one capability.** State it in a single sentence. If it needs an "and", you have two
  scopes — split, and scope the dominant one (note the other).
- **The boundary** — half of a house scope. Name what it *refuses* to do: network-free,
  deterministic, side-effect-free, no resolution / no scoring / no enrichment, a pure function.
  Embedded data is a small table, **not a third-party dependency**. A scope is defined as much
  by its no's as its yes's — lead the boundary hard.
- **Its place in the family.** What `<SIBLINGS>` it counters or complements, what gap it fills,
  and the **symmetry**: name what *consumes* it and what it *consumes*. In this house that is
  usually explicit (generate ↔ detect; producer ↔ consumer) — a detector scope names the
  generator it detects, and vice-versa, so the pairing is a build contract, not an afterthought.
- **Naming.** Working name + 2–3 alternatives + a one-line rationale. Close with
  "Named + scoped `<date>`".

## 1. The house shape — the section skeleton

Fill this in; drop `API`/`Core` for a composition (use an integration table), keep everything
else:

```markdown
# <NAME> — scope

**What it is.** A pure-Go, zero-dependency <ONE-LINE WHAT-IT-IS> — <counter/complement
to a sibling>. <the one capability, concretely>. Named + scoped <date>.

*(Name: <NAME> <rationale>; alternatives: <a>, <b>, <c>.)*

**Where it fits.** <sibling relations; the gap it fills; orthogonality; pointer to the
composition/consumer that wires it.>

**Boundary.** <the hard no's — network-free, deterministic, pure function, no resolution/scoring;
data is embedded, not a dep.>

## API                      # smallest real capability, in Go signatures
## Core                     # algorithm, embedded tables, determinism
## Deliberately out (YAGNI) # non-goals, each with a one-line why
## Consumers + wiring       # table: who uses it, how
## Tests / fuzz / bench     # table/golden + differential round-trip vs a sibling + fuzz
## Guarantees              # each a sentence a test could falsify, with its operator signal
## Sequencing               # build order, standalone-ness, the house skeleton
```

## 2. What it is / Where it fits — the lead

Two bold-lead paragraphs. `**What it is.**` opens with "pure-Go, zero-dependency", states the
one capability concretely (a real example label, not lorem), and frames it against a sibling
("the counter to the detector it pairs with", "the edit-distance sibling of the similarity library"). `**Where it fits.**` places
it among `<SIBLINGS>`, says which class/gap it owns, and asserts its orthogonality (it does the
one thing the others don't).

## 3. Boundary

The `**Boundary.**` paragraph makes the no's explicit and non-negotiable: network-free,
deterministic, side-effect-free; a pure function (`input → output`); no resolution / scoring /
enrichment; embedded data, not a dependency. If a networked or opinionated stage is tempting,
name it and hand it to a consumer — that refusal is the scope's spine.

## 4. API — the smallest real capability

Go signatures, in a code block. Rules: operate on the **caller-normalised** unit
(the house convention — the caller lowercases/strips/normalises first); expose the *smallest*
surface that is actually useful (a `Do(x)` plus a `DoWith(x, Options)` for
selection/caller-data, mirroring `Permute`/`PermuteWith`); push caller-supplied data (wordlists, TLDs) into `Options`, ship none of it.
Every type earns its place — if you can't name a consumer for it, cut it.

## 5. Core

The load-bearing algorithm in a few lines, embedded tables (curated subset + growth path, **not
a dep**), and the determinism guarantee (same input → same output). Enough that a reader can
judge feasibility and cost, not a full implementation.

## 6. Deliberately out (YAGNI for "smallest")

A bulleted non-goals list, **each with a one-line why**, and each pointing at where that job
actually lives (a sibling, a consumer, a later phase). This section is why the scope is small;
an "out" with no rationale is a decision not yet made.

## 7. Consumers + wiring, Tests and Guarantees

- **Consumers + wiring** — a table: each consumer, its use, the one-line wiring. If nothing
  consumes it, it should not be built.
- **Tests / fuzz / bench** — table/golden vectors for the core; a **differential / round-trip**
  against the paired sibling (the house signature: generate → detect, or two libraries that
  must agree byte-for-byte); a fuzz target for every parser / trust boundary (never panics,
  output bounded); a bench at representative sizes. Name the *payoff* test explicitly, and the failure variants each
  test must cover or the standard matrix ([B1 §5](B1-build-prompt-template.md#5-test-clauses-and-the-failure-variant-matrix)).
- **Guarantees** — a table, one row per promise the unit makes (durability, ordering, bounds, staleness,
  determinism): the sentence, the test that would falsify it, and the **operator signal** (how someone on
  call sees it lapse: a metric, a health field, a `warn` log; or "none, deliberately" and why). The build
  prompt quotes this table ([B1 §4](B1-build-prompt-template.md#4-guarantees-and-their-tests)) and A5 and A7 audit against it, so a
  promise left out here is a promise nobody checks.

## 8. Sequencing + house conventions

Where it sits in the build order, whether it is standalone (no consumers needed to land it), and
the house skeleton facts, stated plainly and taken from [scaffold](D3-scaffold.md) (shown for Go; a Rust unit takes them
from [D3 for Rust](D3-scaffold-rust.md)): module
`github.com/<ORG>/<NAME>`, a flat root package that is the library (`pkg/` only as it outgrows
one package), `app/<NAME>` CLI, `GOWORK=off GOPRIVATE=github.com/<ORG>`, standard-library-only /
zero-dependency, `docs/` + `example/`, **v0.1.0 start (never past v0)**, and **no `LICENSE` while
private** (Apache-2.0 is added on going public: [L4 §6](L4-release.md#6-going-public)). For an extension: v0.2.x tags, API-stable additions
only. For a composition: no repo — it lives as the integration doc / an `example/`. An approved scope hands
on in order: [scaffold](D3-scaffold.md), then the build prompt written from [B1](B1-build-prompt-template.md) and reviewed by
[B0](B0-build-prompt-review.md).

## 9. Validate the scope before it lands

- One capability, stated in one sentence — no smuggled "and"?
- Boundary explicit — the no's named, the networked/opinionated stage handed to a consumer?
- API is the *smallest real* surface — every type has a named consumer?
- Every "deliberately out" item carries a why and a where-it-lives?
- A consumer and the payoff (differential/round-trip) test are both named?
- Generate ↔ detect / producer ↔ consumer symmetry stated — the paired sibling named?
- Every guarantee a sentence a test could falsify, with its operator signal (or "none, deliberately" and why)?
- Fits the v0 + skeleton conventions (module path, zero-dep, v0.1.0, no `LICENSE` until public)?

Fail any → fix before it becomes a repo. A scope that passes is one [scaffold](D3-scaffold.md)
can scaffold and a reviewer can hold the build to.

## Track it as an issue

An approved scope is **filed as a `type:scope` issue** — the buildable unit on the tracker, not
just a doc. A governed or cross-repo scope needs a second sign-off before it moves to
`status:approved`; a solo scope the author greenlights (a lead's own scopes are approved by
authorship). A larger scope opens a `tracker:epic` whose `type:feature` issues the
build closes one at a time; every PR closes ≥1 (`Closes #N`). (Issue vocabulary + merge gate:
[conventions §8](conventions.md#8-issues).)

---

*Where this sits:* an authoring template, sibling to [scaffold](D3-scaffold.md) (scope →
scaffold → build). Its output is
`docs/design/scope.md` in the repo it builds; a roadmap of several items becomes several scopes, grouped by flavour
(new module / extension / composition) with a build order across them.
