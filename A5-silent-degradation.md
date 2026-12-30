# A5 — Silent degradation

Find every state in which `<REPO>` **keeps running, keeps answering, and has stopped providing a guarantee
it advertises**, and for each one answer the only question that matters on call:

> **Could an operator tell, from the metrics and logs alone?**

This is not the crash audit. A crash is loud and gets fixed. This pass is for failures that look exactly like
health: the queue that is empty *because* it overflowed, the filter that stopped answering negatives and is
merely slower, the backup that has not run since Tuesday. Report-only. Applies when a stated guarantee
exists; budget the "any other pass" row of [conventions §2](conventions.md#2-tiers-budgets-and-stop-rules).

**Rules.** A guarantee must be **named** (a design-doc section, a README claim, a flag's help text) before
its lapse can be a finding. The test is the **operator's view**, not the debugger's. **Absent and zero are
different findings, and zero is worse**: a series that reads `0` while the subsystem is not running is a lie
in the reassuring direction.

## 0. Enumerate the guarantees

Read the design doc, the README, the build prompt's guarantees table if there is one
([B1 §4](B1-build-prompt-template.md#4-guarantees-and-their-tests)), and **every flag's help text** — an
interval or a budget is usually a promise in disguise.

| Guarantee | Where stated | Mechanism that provides it | Signal the build declared |
|---|---|---|---|

**A flag whose help text makes a promise is a guarantee.** Most findings come from that sentence.

## 1. Where each guarantee lapses quietly

For every row: the condition in which the mechanism stops providing it while the system keeps serving.
Shapes to check, not a limit: a bounded queue that overflows (drained and gave-up look identical at the
gauge); a correct refusal (a cache or filter that declines and silently reverts to a slower path); a
retention window a consumer falls out of; a periodic job that stops (the last success is the signal, the
count of runs is not); a degraded dependency the request path deliberately ignores (an audit sink, an
exporter); a capability that never initialised and has run as a no-op since.

## 2. Signal and classification

Look for an exported metric, a log at `warn` or above, or a health field. Mark each state:

| Mark | Meaning |
|---|---|
| ✅ | a signal exists and an operator could alert on it |
| ⚠️ | log only: discoverable after the fact, not alertable |
| ❌ | nothing: indistinguishable from health |

Then the three tests that catch a signal that exists and does not work:

1. **Freeze.** A value pushed on the same timer as the work freezes at its last good reading when the loop
   dies. "How long since…" must be **computed at scrape time**, so a stalled subsystem shows it growing.
2. **Never ran.** What does the signal read on a process that has never succeeded? If `0` also means "just
   succeeded", the metric is most wrong exactly when nothing is protected.
3. **Assignable counter.** A counter that is `Set` rather than added to cannot survive a restart or a second
   writer. Publish deltas; let the subsystem own the total.

## 3. The recurring shape

An **exported accessor whose only plausible consumer is a metric or a log, with no caller**, is a finding by
itself: the method computes the right answer and nothing asks. It is the commonest shape this pass finds.
Read the latest A1 run's `deadcode.txt` ([A1](A1-torture-chamber.md) owns dead code) and take the lines
marked `route: A5`, plus any accessor of this shape A1 left as `keep`. If no A1 run exists on this head, run
`deadcode -test ./...` (seconds) and keep only these accessors; do not judge the rest. Then grep for the inverse: fields or methods named `…Dropped`, `…Failed`,
`…Degraded`, `…Truncated`, `…Stale`, `…Skipped` that are written and never read.

Each candidate uses the [finding form](conventions.md#4-the-finding-form-and-verdicts) plus **Guarantee**
(where stated) and **Signal** (✅ / ⚠️ / ❌ and what it should be). Verify per the
[skeptic economy](conventions.md#5-skeptic-economy); a ❌ on a durability or delivery guarantee is HIGH.

## Output

`<RUN>/silent-degradation.md`: conventions header; **the ledger** (every degraded state, its guarantee, its
signal, its mark), which is the artifact the next author reads to learn the bar; a short section per ❌ and
⚠️ (guarantee, state, why invisible, what the signal should be); **deliberate exclusions** with reasons (a
state absent from the ledger means nobody looked; a listed exclusion means somebody decided); the rule the
pass produced, if any. Fixes (adding the signal) are proposed, not applied; they become issues.

*Why this pass exists:* in a real run, three states had the identical shape (an accessor that computed the
answer, and no caller), and `deadcode` had reported all three for weeks. The worst was a backup runner whose
failures nothing exported while its flag's help text called the interval an RPO.
