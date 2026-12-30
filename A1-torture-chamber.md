# A1 — The torture chamber

Four kinds of report-only auditor read the code; an adversarial skeptic tries to refute every candidate;
only survivors are acted on; the whole gate is re-run after the fixes. This is the baseline pass of every
audit and the pre-flight gate of every release.

It absorbs the old A2 (the four dimensions): `<MODE>=quick` is A2's quick read, phases 0–1 only, candidates
not verdicts, nothing filed or changed. Use quick for an unfamiliar or fast-moving repo, or to scope before
a full run. Anything that will become a commit or an issue goes through the full chamber.

**Inputs**: `<REPO>`, `<WHAT>`, `<TIER>`, `<SCOPE>`, `<SHARDS>` with their lens assignment, and the
carry-forward list, all from the [A0](A0-audit-planner.md) plan. Budget: the A1 row of
[conventions §2](conventions.md#2-tiers-budgets-and-stop-rules). Diff-scoped runs read the diff plus each
changed function's callers and callees, not the whole shard.

## 0. Baseline (main loop)

Run the [gate](conventions.md#7-the-gate). Red is not a finding to verify, it is the first fix (or the
reason the run stops). Save `deadcode -test ./...` output to `<RUN>/deadcode.txt`; it and the `staticcheck`
output go to the A+B and C lenses as input. Record the
non-test LOC per shard actually read later, for the coverage statement.

## 1. The lenses (concurrent, report-only)

Each lens is a fresh [`audit-lens`](agents/audit-lens.md) agent (A+B uses `least-code`) with the repo path, `<WHAT>`, its shards, and the carry-forward list. It verifies
every claim against the code (no claim from memory of the stack), edits nothing, and returns at most 15
candidates per shard in the [finding form](conventions.md#4-the-finding-form-and-verdicts), ranked.

**A+B — dead code, simplify, dedup, least-code.** Run as the [least-code](agents/least-code.md) agent. It
owns `deadcode.txt`: each symbol gets a disposition appended on its line (`delete`, `keep: exported API`,
`keep: <reason>`, or `route: A5` for an accessor whose only plausible consumer is a metric or log). Code more
complex than its behaviour needs: convoluted flow, redundant checks, wrappers that only forward, interfaces
with one implementation, knobs nobody sets, helpers used once, hand-rolled code the stdlib replaces.
Duplication: a cluster of 3+ occurrences (or 2 substantial ones) with every `file:line`, the proposed single
helper, and a "considered and not recommended" list. Name what *looks* reducible but is load-bearing.
Before proposing a merge, classify the copies with [A6's merge-or-pin table](A6-format-compatibility.md#3-merge-or-pin):
**persisted-format code** (an encoder, decoder, a hash that is stored or decides placement) is recorded with
`defer: A6` and never merged here; pure functions and shared mechanisms are A1's to merge.

**C — correctness, concurrency, lifecycle, performance defects.** Per shard. Real defects with a concrete
failure path (inputs or state → wrong output, crash, leak, cost): swallowed errors, `defer Close` on writers,
edge cases (nil, empty, zero, negative, max, malformed numbers), time and window boundaries; shared state
(mutex coverage, map writes under `RLock`, check-then-act); **lifecycle** (Close under a live reader or
iterator, use after Close, descriptors and goroutines on every failed open and early return, slices aliased
to a reader then mutated). Security defects seen in passing (an unbounded allocation from input, string-built
SQL or commands, a secret compared with `==`) are recorded and tagged `route: A3` when A3 is scheduled; the
boundary-by-boundary hunt is A3's. Performance *defects* only: quadratic work on input, N+1 queries, a lock
held across I/O; each is tagged `perf-defect` so [L2](L2-performance.md) starts from them. Severity per
[conventions §4](conventions.md#4-the-finding-form-and-verdicts).

**D — doc and comment drift.** Every concrete claim in README, `docs/`, doc comments, flag help and examples
against the code: routes, verbs, flags, defaults, limits, error behaviour, file paths, dependency claims
(`go list -m all`), described flows. Also **superseded statements**: for each entry in `decisions.md` (or
the repo's decision record), grep the docs for the behaviour it replaced. Per drift: the doc `file:line` and
its exact words, the code `file:line`, a concrete correction. Report the clean checks too, so the reader
knows what was verified.

Each lens ends with its coverage line: shards and files read closely, skimmed, not read.

## 2. Verify (the torture)

Per the [skeptic economy](conventions.md#5-skeptic-economy), with
[`audit-skeptic-v2`](agents/audit-skeptic-v2.md): the claim and the code, never the auditor's reasoning;
default refuted. Reproduce every correctness and security candidate at HIGH or above in a **copy**; three
lenses for CRITICAL. A candidate two lenses found independently is high-confidence.

Carry-forward items from a prior record are re-verified the same way; a carried REFUTED item raised again
without new grounds is dropped without a skeptic.

## 3. Apply

Under [conventions §6](conventions.md#6-fixing), with [`audit-fixer-v2`](agents/audit-fixer-v2.md), one
finding per commit. Apply without asking: doc fixes, simplifications, dedup outside persisted-format code,
low-risk correctness fixes. Ask first: security boundaries, formats, exported API, documented behaviour.
Every behaviour fix ships the regression test that failed before it (ideally the phase 2 reproduction).

## 4. Re-validate

The extended gate ([conventions §7](conventions.md#7-the-gate)): the gate, golden and differential suites
byte-for-byte (a simplify or dedup fix is only safe if observable output does not move), the fuzz targets
within the pass fuzz budget (diff-touching first), `govulncheck`. A fix that cannot pass is reverted, and its finding goes back to PLAUSIBLE with the
reason.

## 5. Output

`<RUN>/audit-findings.md` in the [conventions report shape](conventions.md#3-the-run-folder-and-the-report):
header, top line, one findings table across the lenses (`ID · lens · title · sev · verdict · disposition ·
anchor`), prose for CONFIRMED HIGH+ with their reproduction, deferred-to-A6 list, deliberate non-changes,
refuted list, the `deadcode.txt` dispositions (counts, and the file beside it, which A5 and A7 read), coverage
statement (shards × lenses: read / skimmed / not read, and the issue filed for each
not read). One file, not five. Issues per [conventions §8](conventions.md#8-issues).

**Re-runs**: none, except diff-scoped per [conventions §2](conventions.md#2-tiers-budgets-and-stop-rules)
rule 2, and the L4 pre-flight (diff-scoped from this run's head).
