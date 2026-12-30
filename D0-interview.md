# Prompt — design interview (develop a roadmap or scope with Claude)

**What it is.** A Socratic elicitation harness: instead of writing a
[roadmap](D1-roadmap.md) or [scope](D2-scope.md) cold, you *develop* it in a
structured interview — Claude asks **one question at a time**, reflects your answer back,
challenges anything vague, and only advances when the answer is concrete and testable. After the
last section Claude drafts the doc from the captured answers for your review. Same spirit as the
[reasoning manual](manuals/claude-reasoning.md), pointed at design elicitation.

**The order it serves.** The design phase runs **roadmap → scope → scaffold**: first the *area*
plan (many units), then a *scope* per ripe unit, then [scaffold](D3-scaffold.md) the repo. Interview
the **roadmap** first when the area is fuzzy; interview a **scope** directly when the unit is
already named (often a `type:scope` issue a roadmap spawned). The design cycle is roadmap → scope → scaffold.
The interview is interactive: run it in the main session on the reasoning model; it sits outside the tier
and budget rules of [conventions §2](conventions.md#2-tiers-budgets-and-stop-rules). After [D3](D3-scaffold.md) the
build set takes over: the build prompt is written from [B1](B1-build-prompt-template.md) and reviewed by [B0](B0-build-prompt-review.md).

## The method (how Claude runs the interview)

- **One question at a time.** Never a questionnaire dump — ask, wait, reflect, then the next.
- **Reflect before advancing.** Restate the answer in one line ("so the one capability is X") and
  get a yes before moving on; a misread here poisons the whole doc.
- **Challenge vague answers.** "It handles domains" is not an answer; "it maps a URL to one
  canonical host key" is. Push until concrete and testable — the bar is *would two engineers read
  this the same way?*
- **Surface assumptions.** When an answer implies something unstated ("…so the caller normalizes
  first?"), say it and confirm — don't bury it.
- **Interview the no's as hard as the yes's.** Half of a good scope is what it *refuses*.
- **Converge, then draft.** When a section's questions are answered concretely, summarize it and
  move on. Draft the doc only after the last section — by then it writes itself.
- **Don't invent.** If the human doesn't know, that's an open question / research item, not a gap
  for Claude to paper over.

## Part 1 — the roadmap interview (the area)

Run when planning *across many units*. Each step fills one [D1-roadmap](D1-roadmap.md)
section; the **push back if** is where interviews go wrong.

1. **The base.** *What exists today — the shipped repos, the current capability, the known
   limits?* **Push back if** it's aspirational ("we have X") when X is half-built; get the real state.
2. **The invariant.** *Is there a property of the base that constrains what's even worth building?*
   → the corollary that reprioritizes everything. **Push back if** none surfaces — probe: what does
   the base make cheap, and what impossible?
3. **The gap.** *What can't we do that we need to — as a matrix (item × the dimensions that
   matter)?* then *what single property unifies what's missing?* **Push back if** it's a wish-list
   with no unifying insight.
4. **Classify each gap.** *New module, a mode on an existing lib, a composition of what we have, or
   an external process?* **Push back if** everything is "a new repo" — most gaps are compositions.
5. **Build vs compose.** *What principle decides build-new vs wire-existing here?* → the strategy.
6. **Rank + order.** *By value × dependency, what's first — and what must precede what, and why?*
   **Push back if** the order ignores a dependency (X needs Y's table).
7. **Deferred + boundary.** *What's deliberately not-now (with a why), and what's a consumer's or
   external job?*

Close: Claude restates the base, the unifying gap, the classification, and the phased order; on
confirmation, drafts the roadmap and lists the issues it commissions.

## Part 2 — the scope interview (one unit)

Run when the unit is named. Each step fills one [D2-scope](D2-scope.md) section.

1. **The one capability.** *In one sentence, what is this — and if it needs an "and," which half
   is it?* **Push back if** it's two things; split, scope the dominant, note the other.
2. **The boundary.** *What does it deliberately refuse — network, resolution, scoring, state?*
   **Push back if** the no's are empty; a scope with no boundary isn't scoped.
3. **Place & pair.** *What sibling does it complement or counter; what consumes it, what does it
   consume?* → family fit + the generate↔detect / producer↔consumer pairing.
4. **Smallest real API.** *The smallest surface that's actually useful — the signatures.* **Push
   back if** a type has no named consumer; cut it.
5. **Core.** *The load-bearing algorithm/data in a few lines; where's the determinism?* → enough
   to judge feasibility and cost.
6. **Deliberately out.** *What's tempting but out — each with a why and where it lives instead?*
   **Push back if** an "out" has no rationale.
7. **Guarantees.** *What must always hold, each as a sentence a test could falsify, and how would
   someone on call see it lapse?* → the Guarantees section, which the build prompt quotes
   ([B1 §4](B1-build-prompt-template.md#4-guarantees-and-their-tests)). **Push back if** a guarantee is "robust"
   or "fast" with no number or observable.
8. **Consumers + the payoff test.** *Who uses it, and the one differential / round-trip test that
   proves it?*

Close: Claude restates the capability, the boundary, and the paired sibling; on confirmation,
drafts the scope and (when approved) the `type:scope` issue.

## Hand-off

The interview's output is a **draft**, not a fait accompli — review it against the
[scope](D2-scope.md) / [roadmap](D1-roadmap.md) validation checklist. Then a roadmap
**commissions** its issues; a scope becomes a `type:scope` issue and, once approved, feeds
[scaffold](D3-scaffold.md), then the build prompt ([B1](B1-build-prompt-template.md), reviewed by [B0](B0-build-prompt-review.md)). A governed/cross-repo scope needs the second sign-off; a lead-authored
scope is approved by authorship (per your merge rule).

## The discipline (every interview carries)

- **Concrete over vague** — advance only on an answer two engineers would read the same way.
- **One capability per scope; one area per roadmap** — the moment a second thing appears, name it
  and decide: split, defer, or its own doc.
- **The boundary is half the design** — elicit the no's explicitly.
- **Every "out" and every "deferred" carries a why** — an unexplained omission is a decision not
  yet made.
- **Claude drafts; the human owns.** The doc is yours to approve, edit, or reject — the interview
  produced it *with* you, it doesn't ratify it.
