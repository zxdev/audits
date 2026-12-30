# B0 — Build prompt review

Review a build prompt **before** a session runs it. Report-only. The output is a list of edits to the prompt
and a list of questions for the owner; nothing is built.

**Why.** Six of the 61 findings A1 made after two green builds were the spec's own fault:
a section that contradicted another, a rule with no mechanism (a "no file over ~600 lines" rule beside a
layout that prescribes one large file), a formula that was wrong, a security property the docs over-claimed.
Fifteen more were failure variants a test clause named but did not enumerate. All of those were visible in
the prompt before a line of code existed, when fixing them cost one edit. B0 also checks the prompt
against [B1](B1-build-prompt-template.md), so a build cannot start without the per-gate review that catches
the rest.

**Inputs.** `<PROMPT>` (the build prompt) and every document it says to read first (scope, design,
decisions). Placeholders and budget: [conventions §1–2](conventions.md#1-placeholders). B0 uses the
"any other pass" budget for the build's tier.

## Phase 1 — Two lenses (fresh agents, concurrent)

Each lens is an [`audit-lens`](agents/audit-lens.md) agent. It gets the prompt and its read-first documents, nothing else, and returns candidates in the
[finding form](conventions.md#4-the-finding-form-and-verdicts).

**Lens 1 — consistency and ambiguity.**
- Every pair of sections that constrain the same thing: layout vs size limits, CLI vs maintenance rules,
  format section vs write path, a closed decision vs the body text, a term used with two meanings.
- Every place a builder would have to **guess**: a byte layout, a hash, a key rule, a number syntax, an
  error class, a default, what "atomic" or "durable" means here. Each becomes an owner question with the
  options, or an explicit "prefer the smaller, safer behaviour and record it".
- Every formula and number: recompute it (a disk bound, a capacity, a budget). Check the boundary case (one
  record, zero, the cap).
- Every stated rule that has no mechanism: "stdlib only", "no file over N lines", "no exported symbol without
  a caller", "every field is authenticated". Each needs a gate step, a test, or a softer sentence.
- Every security or durability claim the prompt tells the builder to write into docs: is it something a
  test could falsify? An over-claim in the spec becomes an over-claim in the README.

**Lens 2 — testability and gates.** Check against [B1 §4–§7](B1-build-prompt-template.md#4-guarantees-and-their-tests):
- **Traceability**: every guarantee and every "must" has a named test (an ID) and the phase it lands in.
  List the guarantees with no test.
- **Failure variants**: each test clause lists its variants, or points to B1's standard matrix. A clause
  that names a path ("reads racing deletes") but not its siblings (a Reader vs an Open path, a damaged vs a
  healthy file, a directory vs a file, Close vs delete) is a candidate.
- **Concurrency and lifecycle**: every type the prompt calls safe for concurrent use has a concurrent test
  clause, a Close-under-live-use clause, and a descriptor-count clause on failed opens.
- **Gates are falsifiable**: each gate criterion names the command or measurement and the number that fails
  it. "Works", "fast", "robust" are not criteria.
- **Gates are sized**: a gate with more than about 10 criteria, or one that needs data or hardware the
  environment section does not supply, is a candidate to split. (One real build's G2 carried about 20 criteria.)
- **The build carries its own review**: every gate runs [B2](B2-gate-review.md); docs for a phase are
  written in that phase; goldens are frozen in the phase that defines the format; the build ends by handing
  off to A0 in a fresh session, not by auditing itself.
- **Inputs exist**: every file, dataset, credential and host the prompt names exists or is listed as an
  owner input with a placeholder.

## Phase 2 — Verify

One batch skeptic ([conventions §5](conventions.md#5-skeptic-economy)) per lens's list; HIGH candidates
(a contradiction that changes what gets built, a guess on a format or hash, a wrong formula) get their own.
The skeptic's question is: *is this already answered elsewhere in the prompt or its read-first documents?*

## Output

`<RUN>/build-prompt-review.md` (here `<RUN>` is the repo's `docs/audits/<date>-B0/`; if the repo does not
exist yet, `<dir of PROMPT>/reviews/<date>-B0/`), with the [conventions header](conventions.md#3-the-run-folder-and-the-report),
then three sections:

1. **Edits** — each CONFIRMED or PLAUSIBLE finding as a concrete change to the prompt (quote the old text,
   give the new), ranked.
2. **Owner questions** — numbered, each with the options and B0's recommendation.
3. **Traceability table** — guarantee → test ID → phase, with the gaps marked.

The prompt is not run until the owner has answered the questions or written "builder decides" against
each. A second B0 is run only if the edits rewrote more than a third of the prompt, and it is scoped to the
changed sections.
