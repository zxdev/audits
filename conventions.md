# Audit conventions

What every pass in this suite shares. A pass prompt says *what* it looks for; this page says how every
pass names things, records them, verifies them, spends its budget and hands on. A pass never restates a
section of this page; it links to it. Commands for each capability are in [toolchains.md](toolchains.md).

## 1. Placeholders

| Placeholder | Meaning |
|---|---|
| `<REPO>` | path to the repo root, and its `owner/name` |
| `<WHAT>` | one line saying what the system is, so correctness and security judgments are grounded |
| `<TIER>` | `S`, `M` or `L` ([§2](#2-tiers-budgets-and-stop-rules)), set by A0 |
| `<SCOPE>` | `full`, or `diff <base>..<head>` |
| `<BASE>` | the commit a diff-scoped run starts from (a prior record's audited commit, or the last tag) |
| `<RUN>` | the run folder, `<REPO>/docs/audits/<YYYY-MM-DD>-<PASS>/` |
| `<SHARDS>` | A0's partition of the non-test source: shard name → packages → LOC |
| `<GATE>` | the repo's gate command ([§7](#7-the-gate)) |
| `<AUDITS>` | where this suite is checked out; a pass is started with `Run <AUDITS>/<pass file> for this repo` |
| `<ORG>` | the VCS org your modules live under (`github.com/<ORG>`); used for `GOPRIVATE` and the public-set screen |
| `<PROJECT>` | a short upper-case env prefix for opt-in test tiers (`MYAPP`) |
| `<PASS>` | the pass ID (`A1`, `L2`, `B0`) |
| `<MODE>` | `full` (default) or `quick` (A1 only: phases 0–1, candidates, nothing changed) |
| `<HEAD>` | the commit being audited; `git rev-parse HEAD` at the start of the pass |
| `<PROMPT>` | B0 only: the path of the build prompt under review |
| `<VERSION>` | L4 only: the version being released (`v0.3.1`) |

**No A0 plan?** A pass started without one fills its own inputs and labels them *inferred* in its header:
`<TIER>` from a LOC count and [§2](#2-tiers-budgets-and-stop-rules)'s rules (M when unsure); `<SHARDS>` = top-level
package groups of about 5k LOC each; `<SCOPE>` = `full`, or `diff` from the last record's baseline if one exists
([A0 §1](A0-audit-planner.md#1-prior-records)); carry-forward = the refuted list of any prior record of the same
pass. This is the fallback for a single pass; a multi-wave run starts with A0.

## 2. Tiers, budgets and stop rules

This section is what keeps a full run to days of budget rather than days of drift. Every number here is a
**starting value** (labelled *inferred*, 2026-11-18), to be recalibrated from the first runs; A0 may change a
number for one repo and must say why.

**Tier.** A0 assigns it from evidence:

| Tier | Rule |
|---|---|
| **S** | ≤ 3k non-test LOC, no trust boundary, no persisted or wire format, one process |
| **L** | any two of: > 20k non-test LOC; a trust boundary reachable from the network; a persisted or wire format; more than one process sharing state. **Under 10k non-test LOC, only if one of the two is the network boundary** |
| **M** | everything else, so a small local app with a helper process and saved files is M |

**Whole-suite target** (agent wall-clock, owner waits excluded): S ≤ 1 day, M ≤ 2 days, L ≤ 3 days.
A **day** is 8 hours of agent time, here and wherever the suite says it: 8, 16 and 24 hours.

**Per-pass caps** — auditor lenses / skeptic agents / wall-clock:

| Pass | S | M | L |
|---|---|---|---|
| A1 | 4 / 15 / 2 h | 6 / 30 / 4 h | 8 / 50 / 6 h |
| any other pass | 1 / 8 / 1.5 h | 3 / 15 / 3 h | 4 / 25 / 4.5 h |
| B2 (per phase) | 1 / 5 / 30 min | 2 / 8 / 45 min | 3 / 12 / 1 h |

**What a lens is, per pass** (each lens is one fresh [`audit-lens`](agents/audit-lens.md) agent, unless the pass
names another; the cap above limits how many). Give it the pass's text for that lens, its shards, an ID start and
the candidate cap:

| Pass | Split by |
|---|---|
| A1 | A0's shards (C per shard; A+B per ≤ 15k LOC; D one) |
| A3 | adversary position |
| A4 · B0 | A4: one lens; B0: its two named lenses |
| A5 | guarantee groups (≤ 8 guarantees per lens) |
| A6 | artifact groups (≤ 5 artifacts per lens) |
| A7 | the seven places, grouped: 1–3 · 4–5 · 6–7 |
| A8 · L1 · L2 · L3 · L3b · L4 | the main loop does the work; agents only for skeptics and fixers |

**Clock.** Each pass writes `date -u +%FT%TZ` to `<RUN>/started` at its start and checks elapsed time at each
phase boundary. At 80 % of the wall-clock cap it stops starting new work and moves to its output.

**Stop rules.**

1. **One round per pass.** Coverage comes from A0's shards, assigned up front so one round reads every
   shard. A pass is never re-run "until clean".
2. **A re-run is diff-scoped** and is scheduled only when a fix touched more than 15 % of a shard's LOC, or
   fixed a HIGH or CRITICAL there. It reads the diff, not the repo. The one standing exception is L4's
   pre-flight: A1 diff-scoped from the last A1 head runs before every release unless that diff is docs and
   tests only, under the "any other pass" budget.
3. **A budget hit ends the pass.** Write the coverage statement: what was read, what was not, why. Each
   unread area becomes one issue (`type:audit`, `sev:` by A0's risk for that shard). It is never a silent
   cap and never an automatic next round.
4. **Owner holds never block.** An item that needs the owner goes to `<RUN>/decisions.md` (and the repo's
   decisions ledger if it has one); the pass continues with everything else.
5. **Fixed tool budgets inside an audit**: fuzz 30 s per target and **at most 10 minutes of fuzzing per
   pass** in total, targets touching the diff or the riskiest shards first (long fuzzing is a scheduled CI job,
   not a session); `-count=10` only for benchmarks being compared (a saved baseline counts as compared);
   mutation ≤ 30 mutants at S (security or durability code only), ≤ 60 at M, ≤ 150 at L (A6's one mutation
   per golden is separate and not counted); live tiers one platform, one run, ≤ 10 targets.

**Fixed-shape exceptions to the caps**: B0 always runs its two lenses; B2's spot re-run (one agent) is not
counted as a lens.
6. **Fixes are bounded too.** A pass applies fixes in severity order until its wall-clock cap; CONFIRMED
   findings left unapplied become issues, listed in the report. Nothing is half-applied.
7. **Records are short.** See [§3](#3-the-run-folder-and-the-report).

## 3. The run folder and the report

Every pass writes into `<RUN>` = `<REPO>/docs/audits/<YYYY-MM-DD>-<PASS>/` (committed with the code); a
second run of the same pass on the same day appends `-2`. A pass's main file is named in its prompt; the
folder may also hold `started`, `decisions.md` (owner holds), `issues.md` (drafted issues), `repro/`
(reproduction programs, kept small), `coverage.md`, and pass-specific files (A1 `deadcode.txt`, A8
`mutants.txt`).

**Standing files**, outside run folders and updated in place: `docs/audits/README.md` (the run index),
`docs/audits/NEXT.md` (the hand-off), `docs/audits/benchmark-baselines.md` (L1, L2), `docs/audits/live-targets.md`
(L3), and the build's `docs/gates/G<n>.md` and `docs/gates/b2-tally.md` (B2; created by the first gate). A pass
that needs a previous run's file (A8's mutant list) finds the latest `docs/audits/*-<PASS>/` folder.

Each main file starts with this header:

```markdown
# <PASS> <pass name>: <repo>

| | |
|---|---|
| Tree | <head sha> (scope: full | diff <base>..<head>) |
| Tier · budget | <TIER> · <lenses>/<skeptics>/<wall-clock> allowed · <used> used |
| Model | <reasoning model> for orchestration · <agent model> for lenses and skeptics |
| Result | <one line: counts by verdict, what changed, what is open> |
```

Then a **top line** of at most one screen, then the **findings table** (`ID · title · severity · verdict ·
disposition · anchor`), then prose **only** for CONFIRMED HIGH/CRITICAL findings, then the **refuted
list** (one line each, with the reason), then the **coverage statement**. A record is evidence for the next
reader, not a narrative of the session.

The run index is `<REPO>/docs/audits/README.md`: one line per run (date, pass, scope, result, link),
appended by every pass.

**Legacy records.** Repos audited before this suite keep their flat files (`docs/audits/audit-findings.md`,
`test-ledger.md`, `threat-model.md`, …), often from the torture chamber. **Never move or rewrite them.** New
runs go in dated folders beside them, and the run index links both. A0's carry-forward rules are in
[A0 §1](A0-audit-planner.md#1-prior-records).

## 4. The finding form and verdicts

Every candidate that reaches a skeptic is written so the skeptic can attack one field at a time:

```markdown
- **<ID> <title>** (<lens>, CRITICAL|HIGH|MEDIUM|LOW, conf HIGH|MODERATE|SPECULATIVE)
  - **Claim**: what is wrong, or what must change
  - **Grounds**: file:line, doc §, a command and its output, or the reproduction program
  - **Warrant**: why the grounds entail the claim, in this domain
  - **Rebuttal**: the specific condition under which the claim does NOT hold
  - **Fix**: the proposed change, one or two lines
```

The Rebuttal is mandatory; it is the auditor's own "when would I be wrong", and the skeptic tests it first.
A HIGH filed without a Warrant and a Rebuttal is downgraded to MEDIUM before anyone reads it. A pass may add
fields (A7 adds **Yardstick** and **Cost of the gap**; A5 adds **Guarantee** and **Signal**).

IDs are `<PASS>-<n>` (`A1-12`, `A5-3`) and are never reused within a run.

| Verdict | Meaning |
|---|---|
| **CONFIRMED** | reproduced, or irrefutable on close reading |
| **PLAUSIBLE** | survives the argument; depends on an unverified assumption, which is named |
| **DELIBERATE** | out of scope or decided against; who decided and where |
| **REFUTED** | the skeptic refuted it; kept as one line with the reason |

**Severity** is what it costs to be wrong about, not effort to fix: CRITICAL (data loss, auth bypass,
remote crash, silent wrong answer to a consumer) > HIGH > MEDIUM > LOW (cosmetic, local, self-announcing).

**Labels.** Every claim in a report is *verified* (you ran it: name the command), *reported* (a named
source), or *inferred* (constructed: say from what). Unexecuted checks are listed with the command to run.

## 5. Skeptic economy

The skeptic is what makes an audit worth acting on, and also what made old runs take days. Spend it by
severity. Use the [`audit-skeptic-v2`](agents/audit-skeptic-v2.md) agent; give it the claim and the code,
**never the auditor's reasoning**; it defaults to REFUTED when uncertain.

| Candidate | Verification |
|---|---|
| CRITICAL | three skeptics with distinct lenses (*does it reproduce?* / *is the code load-bearing?* / *is the fix behaviour-preserving?*); majority refute kills it; reproduction required |
| HIGH, or any behaviour-changing fix | one skeptic; reproduction required for correctness and security claims |
| MEDIUM | one skeptic |
| LOW, doc, simplify, dedup | **one batch skeptic per ≤ 10 findings** from the same shard; it refutes items individually |
| split vote | escalate one level |
| B0 and B2 (build time) | one batch skeptic per lens for LOW and MEDIUM; HIGH one each |

**More candidates than skeptics.** Rank all candidates across lenses by severity, then confidence, and spend
skeptics from the top. Candidates left when the skeptic cap is reached are recorded as **UNVERIFIED** (not
findings, not acted on) and listed in one issue, `type:audit`, for the next run to verify.

**Reproduction** is a throwaway program or test run **against a copy of the repo**, never the repo's own
tree: `cp -R` or `git worktree add` into the session scratchpad. "Looks wrong" is a candidate; "here is the
program that makes it misbehave" is a finding.

**A copy isolates the source, not the machine.** A program started from a copy, or a test suite run there, still
writes to the real home folder, preferences, keychain, sockets and running services. Before running one:
(1) point its home at a fresh temporary folder, with the *isolated home* row in [toolchains](toolchains.md);
(2) have it print the path it resolved, and check it; (3) list what the row says does **not** move, and either use
the program's own seam for it (a separate preferences suite or service name) or ask the owner first. Repeat this
rule in the prompt of every agent that runs code.

**Cross-validation.** A finding two lenses surfaced independently is high-confidence and may skip to one
skeptic regardless of severity.

## 6. Fixing

Passes that fix (A1, A6's goldens, A7 phase 4, A8's tests, L1, L2) follow these rules.

- **Apply without asking:** CONFIRMED doc fixes, simplifications, dedup (except persisted-format code,
  which is A6's call), and low-risk correctness fixes. PLAUSIBLE findings are applied only in B2 and A7,
  and only when the fix is small and reversible; elsewhere they become issues.
- **Ask first:** anything that changes a security boundary, a persisted or wire format, the exported API,
  or documented behaviour. Present the set; never fold a semantic change into a cleanup commit.
- **One finding, one commit**, using [`audit-fixer-v2`](agents/audit-fixer-v2.md). Each fixer works in its
  own `git worktree` off the wave branch (`audit/<YYYY-MM-DD>-w<n>`); the main loop cherry-picks finished
  commits onto the wave branch one at a time. Fixers run in parallel only on disjoint files.
- **Fast gate per commit, full gate per batch.** Each fix commit passes the fast gate (`gofmt -l`, `go vet`,
  `go build ./...`, `go test -race -count=1` on the touched packages and their in-repo importers; Rust: `cargo fmt --all --check`, then
  `cargo clippy` and `cargo test`, both `--locked`, with `-p` for each touched crate and its in-repo dependents; other stacks: the format,
  lint, type and test lines of their list, narrowed to what the fix touched). The full
  gate ([§7](#7-the-gate)) runs on the wave branch after every 10 cherry-picks and at the end of the pass; a red
  full gate is bisected over that batch and the culprit reverted.
- **Verification of a fix:** a mechanical fix (doc, simplify, dedup) is verified by the gate. A
  behaviour-changing fix ships a regression test that **fails on the pre-fix tree** (the fixer shows it); that
  replaces a separate fix-skeptic, except for HIGH and CRITICAL, which also get one skeptic on the diff.
- **New code climbs the [least-code](agents/least-code.md) ladder**: every new file, exported symbol, config
  field or dependency names its rung. Withdrawing a promise (deleting a claim, flag or criterion nobody needs)
  is a valid fix.
- **Record deliberate non-changes** with their reason, in the findings table (verdict DELIBERATE).

## 7. The gate

The one copy. Every pass and every build prompt links here. A repo with `hack/gate.sh` runs that instead,
provided it covers at least the list for its stack; if it does not, that is a finding.

The passes name the Go commands. In a repo on another stack, use the [toolchains](toolchains.md) row for the
same capability.

**Go**

```sh
export GOWORK=off GOPRIVATE=github.com/<ORG>
gofmt -l .                 # must print nothing
go vet ./...
go vet -tags integration ./...   # only if the repo has build-tagged tiers (L3, L3b); they compile nowhere else
staticcheck ./...
deadcode -test ./...       # reviewed, not necessarily empty: exported API with no in-repo caller is listed
go build ./...
GOOS=linux GOARCH=386 go vet ./...   # only if CI builds a second platform; use the repo's CI matrix
go test -race -count=1 ./...
go mod tidy -diff          # Go 1.23+; no diff
```

**Rust** (from the workspace root)

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings   # includes unused private code
cargo check --workspace --locked --no-default-features   # only if the crate supports it
cargo test --workspace --locked                          # debug: overflow panics
cargo test --workspace --locked --release                # release: overflow wraps, debug_assert! is gone
RUSTDOCFLAGS='-D warnings' cargo doc --workspace --locked --no-deps
cargo +<rust-version> check --workspace --locked         # only if Cargo.toml declares rust-version
cargo +nightly miri test --workspace --locked            # only if the repo has unsafe code
```

`--locked` fails if `Cargo.lock` is out of date. Where features exclude each other, replace `--all-features` with
the combinations CI builds.

**Swift** (a Swift package; an Xcode project runs the same steps through `xcodebuild` with its scheme)

```sh
swift format lint --strict -r Sources Tests      # only if the repo uses swift-format
swift build --force-resolved-versions -Xswiftc -warnings-as-errors
swift test
swift test -c release --scratch-path .build/rel  # release: assert is gone, code is optimised
swift test --sanitize=thread --scratch-path .build/tsan   # only if the repo has concurrent code
```

**Python** (in the repo's own environment)

```sh
ruff format --check .
ruff check .
mypy .                                 # or pyright, whichever the repo uses
python -X dev -m pytest -W error       # unclosed files and un-awaited coroutines fail
```

**TypeScript** (with the package manager whose lock file is in the repo)

```sh
npm ci
npx tsc --noEmit                       # bundlers and test runners do not check types
npx eslint . --max-warnings 0
npx prettier --check .                 # only if the repo uses prettier
npm test
npm run build                          # only if the repo has a build
```

A repo with several languages runs the list for each one it changed, and every list before a release.

Tool versions: the ones the repo pins (in `hack/gate.sh` or CI) win; otherwise `@latest`, with the version
recorded in the run header. A gate that fails with no change in the repo is a tooling event, not a finding.
**Nested modules** (a directory with its own `go.mod`, or a crate outside the Cargo workspace such as `fuzz/`:
`bench/compat/`, `_ref/`, `example/`) are outside these commands; run the gate from each one's directory as well.

Extended gate, run by A1 phase 4, L4's pre-flight, and any pass that changed a parser or format:

- any golden / differential / conformance suite, byte-for-byte;
- the fuzz targets, 30 s each within the 10-minute pass total ([§2](#2-tiers-budgets-and-stop-rules) rule 5),
  using the per-target command in [toolchains](toolchains.md);
- `govulncheck ./...` (Rust: `cargo audit`; Python: `pip-audit`; TypeScript: `npm audit --omit=dev`; Swift: no tool, so by hand).

Other stacks: build the same list from [toolchains.md](toolchains.md) and record it in the A0 plan. A fix that cannot pass the gate is
reverted, not shipped.

## 8. Issues

- Each CONFIRMED or PLAUSIBLE finding not fixed in the pass → **its own issue**, labels `type:audit` +
  `sev:<critical|high|medium|low>`, body = the finding form + a link to the run.
- Trivial fixes batch under one umbrella issue, `type:chore`, "audit cleanup sweep".
- REFUTED and DELIBERATE findings are not work and get no issue.
- Every fixing PR closes its issue (`Closes #N`; the CI regex also accepts `Fixes`).
- Gaps a pass could not close (an untestable-without-X item, an unread shard) → `type:test` or
  `type:audit` issues, so they land on the tracker, not only in the ledger.
- In unattended mode, issues are **drafted** into `<RUN>/issues.md`, not filed.
- The labels must exist before a pass files anything: A0 checks with `gh label list` and lists the missing
  ones (`type:audit`, `type:test`, `type:chore`, `sev:critical`, `sev:high`, `sev:medium`, `sev:low`) for the
  owner to create, or drafts issues until they exist.

## 9. Sessions and the hand-off

- **One fresh session per wave.** Never audit in the session that built the code or ran the previous wave
  (a building session recognises its own choices instead of re-deriving them; a long session gets
  summarised and loses line numbers). Lenses and skeptics are fresh agents.
- **Model split** (the owner's policy): the reasoning model orchestrates and synthesises; Sonnet runs the
  directed single tasks (lenses, skeptics, fixers, the gate reviewer). Do not override an agent's pinned model.
- **The hand-off lives in files.** Each wave ends by writing `<REPO>/docs/audits/NEXT.md`: a
  self-contained prompt for the next wave (repo, pass files, filled placeholders, carry-forward, status
  `ready` or `blocked: <what the owner must do>`). If the next wave needs something said only in chat, the
  record is incomplete.
- **Attended** (default): a wave ends with its branch and a summary; the next starts after the owner merges.
  **Unattended**: the owner pre-approves live targets, credentials and anything that costs money in A0's
  plan; a pass needing an unapproved item is *deferred to attended*, not skipped; issues are drafted, not
  filed; nothing is pushed or tagged.
- Branch per wave from `main`: `audit/<YYYY-MM-DD>-w<n>`. Commit per pass. Do not push unless asked.
- **Parallel sessions in one wave** each work on `audit/<YYYY-MM-DD>-w<n>-<PASS>` and are merged into the wave
  branch in pass order. Each appends its own run-index line; only the **last** session of the wave writes
  `NEXT.md`.

## 10. Public repos

A repo that is or will be public gets L4's private-name screen ([L4 §6](L4-release.md#6-going-public)) as a
blocker, and every record written into it follows the same rule: no private repo names, no internal hosts,
no security detail of an unfixed finding in a public file **or a public issue**: it goes in a private security
advisory (GitHub's draft advisory or private vulnerability report), and the public issue, if any, says only
"see advisory".
