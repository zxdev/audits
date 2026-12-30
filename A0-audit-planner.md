# A0 — Audit planner

Plan the audit of one repo: what it has already been through, what is unusual about it, which passes apply,
how the code is split so one round reads all of it, what each pass may spend, and in what order the waves run.
**Read-only**; it writes only the plan and the hand-off. Run it in a fresh session opened in the repo.

The plan is where runtime is decided. A pass that is not scheduled costs nothing; a shard that is not
assigned is read by nobody; a budget that is not stated is unbounded. Every choice below is written down
with its evidence, so the owner can overrule it in one edit.

## 1. Prior records

Many repos have already been through the torture chamber or other passes. Before profiling:

1. **Find them.** `ls docs/audits/`, and `grep -ril -e 'torture' -e 'adversarial' -e 'REFUTED' docs/audits/`.
   Legacy flat files (`audit-findings.md`, `test-ledger.md`, `threat-model.md`, `security-review.md`,
   `supply-chain.md`, `verification-optimization.md`, …) and dated run folders both count. Also
   `docs/gates/` (a build's gate reports and `b2-tally.md`) and the build prompt's guarantees table. Commits
   that say "review fixes" are not a record: they are leads, with nothing to carry forward.
2. **Fix each record's baseline commit.** The commit the record names as audited; else the commit that
   last changed the record, `git log -1 --format=%H -- <file>`, labelled *inferred* (a record is usually
   committed with or just after its fixes, so this is close to the audited tree, not exact).
3. **Carry forward.** From each record: findings still open (re-verify them, they are cheap leads); REFUTED
   and deliberately-not-changed items (listed in every filled prompt as *do not re-raise without new
   grounds*); what the record says it did not read (those areas get first claim on lenses).
4. **Decide scope per pass.** A pass with a prior record runs **diff-scoped** from its baseline, unless one
   of these holds, checked with the [toolchains](toolchains.md) rows: the non-test lines changed since are
   more than 40 % of today's non-test LOC; the language version the repo declares (`go.mod`'s `go` line,
   `Cargo.toml`'s edition, `Package.swift`'s tools version) was older at the baseline than it is
   today; or the record has no skeptic stage (no `REFUTED` or `skeptic` anywhere in it: a plain read is not a
   torture chamber). Then it runs full, with the reason in the plan.
5. **Never move or rewrite a legacy record** ([conventions §3](conventions.md#3-the-run-folder-and-the-report)).
   Start the run index `docs/audits/README.md` if it does not exist, with one line per legacy record.

## 2. Profile

One table, every row with its evidence (a command and its output, or a file:line):

| Aspect | Find out |
|---|---|
| Stacks | `go.mod`, `Cargo.toml`, `Package.swift` or an Xcode project, `pyproject.toml`, `package.json`, scripts, workflows, Dockerfiles |
| Size | non-test LOC per package, scripts included ([toolchains](toolchains.md)) |
| Processes | one binary, a library, a daemon, several cooperating processes, a cluster |
| Trust boundaries | listeners, file inputs from others, CLI/env input, IPC, outbound calls whose answers are trusted |
| Encoded artifacts | wire frames, on-disk records, caches, checkpoints, stored hashes, placement hashes |
| Stated guarantees | durability, staleness, delivery, retention, rate limits, RPO; flags whose help text promises |
| External systems | services, feeds, registries it talks to |
| Distribution | module, binary release, container image, deployed service, nothing |
| Visibility | private, public, going public |
| Consumers | repos that import it or read its output (search your other repos' manifests for its module or package name, e.g. `grep -r '<module path>' <your repos>/*/go.mod`) |
| Prior records | §1's list, with baselines |

Then a short list of **unique aspects**: what about this repo would make a generic audit miss something
(the one parser that faces the internet; a hash that decides shard placement; a guarantee hidden in a flag).
Each is routed to the pass that owns it ([README, ownership](README.md#who-owns-what)).

## 3. Tier and shards

**Tier** per [conventions §2](conventions.md#2-tiers-budgets-and-stop-rules), with the evidence for each rule.

**Shards.** Partition the non-test source into shards of cohesive packages, each about 5k LOC or less (the
amount one lens can read closely; a starting value, labelled). Give each shard a risk rank: boundary-facing,
format-bearing and concurrent code first. Then assign A1's lenses:

| Lens | Covers |
|---|---|
| C (correctness, concurrency, lifecycle, perf defects) | one lens per shard, highest risk first |
| A+B (simplify, dedup, least-code) | one lens per up to 15k LOC, across shards |
| D (doc drift) | one lens over README, `docs/`, doc comments, flag help, `decisions.md` |

If the lenses needed exceed the tier's cap, do not raise the cap silently. Either raise it with the reason
in the plan, or give the lowest-risk shards a *skim* (one lens, entry points and exported API only) and say
so in the coverage plan. An unassigned shard is a decision recorded here, not a gap discovered later.

## 4. Applicability

| Pass | Applies when | Lite run when |
|---|---|---|
| [A1](A1-torture-chamber.md) | always | diff-scoped per §1 |
| [A3](A3-security-threat-model.md) | a trust boundary exists | one boundary (the network-facing one) |
| [A4](A4-supply-chain.md) | always (a zero-dep module is a 10-minute run) | zero-dep: §1 assertion and §2 only |
| [A5](A5-silent-degradation.md) | a stated guarantee exists | the guarantees in one doc |
| [A6](A6-format-compatibility.md) | an encoded artifact outlives the process or crosses a version | goldens exist from the build: verify and mutation-check only |
| [A7](A7-gap-audit.md) | a yardstick exists (scope, build prompt guarantees, release notes) | diff-scoped to the release |
| [A8](A8-test-strength.md) | tier M or L; or tier S with security or durability code | the highest-risk shard |
| [L1](L1-test-harden.md) | always, scoped by what the coverage ledger lacks | the ledger only, if the build's suite is complete |
| [L2](L2-performance.md) | a hot path or a stated performance budget exists | the top 3 benchmarks |
| [L3](L3-live-integration.md) | it talks to an external system | one target |
| [L3b](L3b-cluster-topology.md) | more than one process or node shares state | phases 0–2, 4, 5: bring-up, crash, partition; an app and its helper on one machine: [folded into L1](L3b-cluster-topology.md#one-machine) |
| [L4](L4-release.md) | something is distributed | pre-flight only |

A skip states what would have to be true for the pass to find something critical, and why that is ruled out.

## 5. Waves and budgets

Start from the [README order](README.md#the-order) and change it with the reason written down. For each wave:
passes, entry (what must be on `main` first), exit (what it hands on), the budget per pass from conventions §2
(or the plan's override), which report phases can run as parallel sessions, and whether it can run
unattended (with the owner pre-approvals it needs: live targets and their pacing, credentials, spend).

Tailor: **promote** a pass whose unique aspect is the repo's main risk (when an external system *enforces* a
stated guarantee, such as a sandbox, run L3 before A3 and A5, which need its answer); **merge** waves for a tier S repo
(three sessions: A0 + A1 + A4 · L1 (+A8) · A7 + L4); **split** a wave that would fill a session's context.
Sum the budgets and compare with the tier's whole-suite target; if it is over, cut lite runs before cutting
passes, and say which.

## 6. Filled prompts

One block per scheduled pass. Reference the pass file; give only the delta, so the pass file stays the one
source of method.

````markdown
### Wave <n> · <PASS> · <full | diff <BASE>..HEAD | lite>
Run `audits/<file>` with <REPO>, <WHAT>, <TIER>, <SCOPE>, <BASE>, <PROJECT> (L3, L3b), budget <lenses/skeptics/wall-clock>.
**Shards and lenses:** <shard → lens> (A1 only)
**Focus:** the surfaces this repo makes risky, highest first, with paths. Observed, not typical-of-the-stack.
**Carry forward:** open: … · do not re-raise without new grounds: … (from <record>)
**Out of scope:** … (reason)
**Unattended:** can run · deferred to attended (reason) · approved targets and pacing: …
````

## 7. Attack the plan

Before writing it out: (1) every skip — did you rule out the critical case or not look? (2) the order — does
any wave consume something a later wave produces? (3) the focus lists — is anything there because it is
typical rather than observed? (4) proportion — a 1k-line tool does not get six waves, and a 30k-line storage
engine does not get a skim of its write path. Record what this step changed.

## Output

`<RUN>/plan.md` (`<RUN>` = `docs/audits/<date>-A0/`): the [conventions header](conventions.md#3-the-run-folder-and-the-report),
then Prior records · Profile · Unique aspects · Tier and shards · Applicability · Waves and budgets (with the
sum against the target) · Owner pre-approvals (including missing issue labels from `gh label list`,
[conventions §8](conventions.md#8-issues)) · Filled prompts · Plan attack. Append to the run index. Write
`docs/audits/NEXT.md` for wave 1 ([conventions §9](conventions.md#9-sessions-and-the-hand-off)): status
`blocked: approve the plan` when attended, `ready` when unattended. Print its body.
