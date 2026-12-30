# A7 — Gap audit: what did "done" leave out?

The build is finished, the gate is green, the other passes have run, and someone has said "done". Find what
was **promised and not delivered, wired, verified, documented or handed on**: the things a green suite cannot
report because nothing was written to check them.

> Green means only that what was asserted holds. This pass hunts for what was never asserted.

Every other pass examines code that exists; this one examines the space around it. It does not re-judge
existing code ([A1](A1-torture-chamber.md)), running guarantees ([A5](A5-silent-degradation.md)) or test
coverage symbol by symbol ([L1](L1-test-harden.md)). Run it last before release, and diff-scoped whenever a
large batch of fixes is declared complete. `<SCOPE>` here also names the yardstick source: the scope issue,
roadmap phase, build prompt or release. Budget: the "any other pass" row of
[conventions §2](conventions.md#2-tiers-budgets-and-stop-rules).

**Rules.** A gap names its **source of truth** (the line that says it should exist). **Absence is evidence
only after a real search**: state the grep, call graph or listing that came up empty. **Do not trust
"done"**: not the PR description, the changelog, or a prior audit's "resolved"; re-derive from the code and
the tracker. **No silent caps.**

## 0. The yardstick

Collect and quote what "complete" meant, numbered, one commitment per line with its source:

- the build prompt's guarantees table ([B1 §4](B1-build-prompt-template.md#4-guarantees-and-their-tests)),
  the scope's acceptance criteria and every "must";
- README, `docs/`, every flag's help text;
- commit messages and PR bodies: `follow-up`, `later`, `for now`, `not yet`, `known issue`;
- `TODO`, `FIXME`, `XXX`, `HACK`, `unimplemented`, `not supported` in source and tests;
- open issues and PRs, anything labelled deferred, every prior audit's open items and decisions ledger.

## 1. The seven places "done" hides gaps

For each yardstick row, then once repo-wide:

1. **Promised, not built.** A criterion, doc claim or flag with no implementation.
2. **Built, not wired.** A flag parsed and never read; a config field never consulted; a handler never
   registered; a metric declared and never emitted. (Unused symbols in general are A1's: read the latest A1
   run's `deadcode.txt`, or run `deadcode -test ./...` if there is none on this head, and judge only flags,
   config, handlers and metrics.) Each finding has two dispositions: **wire it** or **delete it**.
3. **Wired, not verified.** For guarantees, take L1's per-guarantee ledger as the answer and check only that
   its tests exist. A7's own work here is the commitments that are not guarantees (a documented flag, a limit,
   an error message, a platform): does a test reach it, including the error branch, the second platform and
   the recovery path? A test that runs the code and asserts nothing counts as not verified.
4. **Verified, not documented.** Behaviour, flags, limits, formats or failure messages the docs **omit**
   (contradictions are A1-D's); a changelog that skipped a breaking change; an example that no longer runs.
5. **Documented, not operable.** No install path, deploy step, rollback, upgrade or migration note, sizing
   guidance, health check, or runbook for a documented failure message.
6. **Operable, not handed on.** Consumers and neighbours (importers, pinned versions, the deploy target, CI,
   the org's inventory and doc index) not told of a changed API, format or default. When the exported API
   or a format changed since the last tag, also **build each in-house consumer** (A0's consumer list) against the
   new code in a scratch `go.work`, and run its tests; a break is a HIGH candidate.
7. **Handed on, not closed.** Deferred work with no issue; an issue with no owner; a "deliberately not done"
   with no recorded reason; a prior finding marked fixed whose fix is not in the tree.

## 2. Candidates

[Finding form](conventions.md#4-the-finding-form-and-verdicts) plus **Yardstick** (the row number and its
source) and **Cost of the gap** (what breaks, for whom, when). Grounds include the empty search. Rank by
cost of being wrong: a missing rollback outranks a missing doc sentence.

## 3. Skeptic

Per the [skeptic economy](conventions.md#5-skeptic-economy). The skeptic gets the claim, the yardstick row
and the repo, and asks: is it handled where the auditor did not look; out of scope by the yardstick's own
words; already tracked? Verdicts per conventions; DELIBERATE items move to the deliberately-not-open table.

## 4. Close

CONFIRMED and PLAUSIBLE gaps each leave **a fix**, **an issue**, or **a recorded decision**. **Withdrawing
the promise is a valid fix**: a README claim, flag or criterion with no caller and no real need is closed by
deleting it. What is built climbs the [least-code](agents/least-code.md) ladder.

Fix verification per [conventions §6](conventions.md#6-fixing). For HIGH and CRITICAL gaps the fix skeptic
also checks: the test fails without the fix (on a copy); it is the root cause, not the one reproduction; the
exported surface diffed against the last tag ([toolchains](toolchains.md#go)) shows no unintended change;
closing it opened no new gap (unwired code, undocumented flag); the fix is reachable. Tag FIXED-VERIFIED,
FIXED-UNPROVEN (say which check could not run) or REJECTED (rework; never shipped).

## Output

`<RUN>/gap-audit.md`: conventions header; the numbered yardstick; **the ledger** (row · claim · verdict ·
cost · disposition · fix verdict), which is the artifact; a short section per CONFIRMED HIGH+ with its empty
search; the coverage statement (which of the seven places and which parts of the repo were swept); the
**deliberately-not-open table**, so re-raising a settled gap costs a lookup; the rule the pass produced, if
any.
