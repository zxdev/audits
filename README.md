<p align="center"><img src="docs/images/header.jpg" width="100%" alt="zxdev/audits: code security, audits and system verification"></p>

# Audit suite

The zxdev approach to designing a repo, building it cleanly and then auditing it, written as prompts: the **design set** (D0–D3), the **build set** (B0–B2), the **audit
set** (A0–A8), and the **lifecycle set** (L1–L4), plus the agents and reasoning manuals they use. Report-only
review, adversarial verification, fixes under a gate. The torture chamber (A1) is still the centre of it.

New here? Start with the [introduction](docs/introduction.md). To use it, follow the [user guide](docs/userguide.md).
There is also an [executive summary](docs/executive-summary.md) and an [architecture](docs/architecture.md) page.
To see what the method finds on real code, and what it costs, read the [quill](docs/case-study-quill.md) and
[keystore](docs/case-study-keystore.md) case studies.

Two goals pull against each other here, and the suite is shaped by both:

- **Complete**: every risk class a repo can have is owned by exactly one pass, and a run says what it did
  not read.
- **Bounded**: a tier M repo goes from plan to release candidate in about two days of agent time, not a week.
  The levers are a per-pass budget, a skeptic spent by severity, coverage planned up front instead of extra
  rounds, carry-forward of earlier audits, and moving the cheap checks into the build so the audit finds less.

## The prompts

| Set | Prompt | What it does |
|---|---|---|
| Design | [D0](D0-interview.md) interview | one question at a time, develops a roadmap or scope with you; interactive, outside the budgets |
| | [D1](D1-roadmap.md) roadmap | the plan across an area: base, gap matrix, classification, phased order; commissions scopes and issues |
| | [D2](D2-scope.md) scope | one buildable unit: capability, boundary, API, tests, **guarantees with operator signals** (B1 quotes them) |
| | [D3](D3-scaffold.md) scaffold | the repo skeleton: layout, `hack/gate.sh` (conventions §7), labels, docs as headings only; Go, with a [Rust version](D3-scaffold-rust.md) |
| Build | [B0](B0-build-prompt-review.md) build-prompt review | reviews a build prompt before it runs: contradictions, guesses, untestable rules, oversized gates |
| | [B1](B1-build-prompt-template.md) build-prompt template | how to write one: guarantees table, failure-variant matrix, lifecycle matrix, docs-with-code, gates of ≤ 10 criteria |
| | [B2](B2-gate-review.md) gate review | fresh agents review each phase's diff at its gate: docs, least-code, correctness, spec; spot re-run of claimed numbers |
| Audit | [A0](A0-audit-planner.md) planner | prior records, profile, tier, shards, which passes, budgets, waves |
| | [A1](A1-torture-chamber.md) torture chamber | four lenses (A+B least-code, C correctness per shard, D docs), skeptics, apply, re-validate; `quick` mode = old A2 |
| | [A3](A3-security-threat-model.md) security | assets → boundaries → one lens per adversary position → PoCs |
| | [A4](A4-supply-chain.md) supply chain | module hygiene, reachable vulnerabilities, licences, CI surface |
| | [A5](A5-silent-degradation.md) silent degradation | every guarantee, where it lapses quietly, whether an operator could tell |
| | [A6](A6-format-compatibility.md) format compatibility | every encoded artifact pinned with generated goldens; rules on format-code dedup |
| | [A7](A7-gap-audit.md) gap audit | what "done" left out, against a numbered yardstick |
| | [A8](A8-test-strength.md) test strength | bounded mutation testing on the riskiest code (new) |
| Lifecycle | [L1](L1-test-harden.md) test and harden | the hermetic test, fuzz, harness and benchmark suite |
| | [L2](L2-performance.md) performance | profile-driven tuning, allocation playbook, wins locked with `AllocsPerRun` and benchstat |
| | [L3](L3-live-integration.md) live integration | opt-in tier against real external systems; finds distilled into L1 |
| | [L3b](L3b-cluster-topology.md) cluster topology | `<REPO>` as a real multi-process deployment: kills, partitions, real disks |
| | [L4](L4-release.md) release | pre-flight, tag, notes, reproducible build, notices, going public, publish and verify |
| Shared | [conventions.md](conventions.md) | placeholders, tiers and budgets, run folder, finding form, skeptic economy, fixing, **the gate**, issues, sessions |
| | [toolchains.md](toolchains.md) | the command for each capability: Go, Rust, Swift, Python, TypeScript, shell, CI |
| | [AGENTS.md](AGENTS.md) | the entry point for an AI agent: which file to read for which task, and the rules for editing the suite |

The design set (D0–D3) comes before the build set: **roadmap → scope → scaffold → build prompt (B1) → B0 → build**. Each
step's output is the next one's input: D2's guarantees table becomes B1 §4, D3's gate is conventions §7.

## The order

**At build time.** [B0](B0-build-prompt-review.md) once, on the build prompt, before the build starts. Then the
build runs its phases; every gate ends with [B2](B2-gate-review.md) on that phase's diff. The last phase writes
`docs/audits/NEXT.md` for A0 and stops. **The build never audits itself.**

**At audit time**, one fresh session per wave:

| Wave | Passes | Why here |
|---|---|---|
| 0 Plan | A0 | carries forward earlier audits; decides tier, shards, passes and budgets before anything is spent |
| 1 Baseline | A1 · A4 | A1 corrects docs and removes dead code first, so later passes read true docs; A4 is cheap and independent |
| 2 Depth | A3 · A5 · A6, each if it applies | A3 wants corrected docs and a known dependency set; A5 reads the corrected docs as guarantees; A6 rules on format-code dedup A1 deferred and lands goldens before L1 builds around them |
| 3 Fortify | L1 → A8 | L1 builds the suite; A8 measures whether it catches faults and its survivors become tests in the same wave |
| 4 Perf and live | L2 · L3 · L3b, each if it applies | L2 tunes against L1's benchmarks; the live tiers distil into L1's harnesses |
| 5 Close | A7 → L4 (its pre-flight re-runs A1 and A4 diff-scoped) | the yardstick has the most to check once everything else is done |

The report phases of passes in one wave are independent and may run as parallel sessions; their apply phases
serialise on the wave branch.

**Tier S** (≤ 3k LOC, no boundary, no format, one process) is three sessions: A0 + A1 + A4 · L1 (+ A8 for
security or durability code) · A7 + L4.

## Budgets and stop rules

All in [conventions §2](conventions.md#2-tiers-budgets-and-stop-rules). In short: tier S ≤ 1 day (8 h), M ≤ 2,
L ≤ 3 (agent wall-clock, owner waits excluded); a cap on lenses, skeptics and time per pass; one round per
pass; a re-run only diff-scoped and only past a threshold; a budget hit ends the pass with a coverage statement
and issues for what was not read; owner holds never block a wave. Every number is a starting value to
calibrate after the first runs.

What made earlier runs take days, and the rule that answers each (observed in three repos' audit
records, 2026-11):

| Cause | Rule |
|---|---|
| A1 rounds 2 and 3 only to read code round 1 had not reached | A0 shards the code and assigns every shard a lens up front ([A0 §3](A0-audit-planner.md#3-tier-and-shards)) |
| a skeptic per candidate and a fix-skeptic per fix, whatever the severity | skeptic economy by severity; batch skeptics for LOW; the fixer's fails-before-fix test replaces most fix-skeptics ([conventions §5–6](conventions.md#5-skeptic-economy)) |
| about 35 lenses across 7 waves for one repo | caps per pass and tier; lite runs; A0 sums the budgets against the tier target |
| passes re-deriving each other's work (L1 redoing A1; A5 and A7 re-running dead code) | one owner per concern (below) |
| records of ~16,500 lines | a one-screen top line and a table; prose only for HIGH+ |
| gates with ~20 criteria and long phases in the build | B1: a phase is about a day, a gate ≤ 10 criteria; B0 checks it |
| owner questions stalling a wave | holds go to a ledger and the wave continues |

## Who owns what

| Concern | Owner | Others |
|---|---|---|
| doc and comment drift | A1-D (B2 during a build) | A7 checks only what is missing from docs |
| dead code, unused symbols | A1 (B2 during a build) | A5 keeps metric accessors with no caller; A7 keeps flags and config never read |
| simplify, dedup, least-code | A1-A+B | persisted-format code: A6 decides |
| correctness, concurrency, lifecycle | A1-C | A3 goes deeper at trust boundaries |
| security depth | A3 | L1 builds the tests A3 asks for |
| dependencies, vulnerabilities, licences | A4 | L4 turns the licence matrix into notices and SBOM |
| guarantees that lapse silently | A5 | B1's guarantees table declares the signal up front |
| formats, goldens, version skew | A6 | B1 generates goldens in the format's phase |
| completeness against promises | A7 | |
| whether tests catch faults | A8 | |
| building tests, fuzz, harnesses, benchmarks | L1 | |
| performance tuning, allocations | L2 | A1-C reports performance defects only |
| live external systems · real topology | L3 · L3b | |
| release, notices, metadata, going public | L4 | |
| the gate | [conventions §7](conventions.md#7-the-gate), one copy | everyone links to it |

## Running it

**A new build**: write the build prompt from [B1](B1-build-prompt-template.md), run [B0](B0-build-prompt-review.md)
on it in a fresh session, answer its owner questions, then hand the prompt to a fresh build session.

**An existing repo**, attended (the default). In a new Claude Code session opened in the repo:

```text
Run <AUDITS>/A0-audit-planner.md for this repo.
```

A0 writes `docs/audits/<date>-A0/plan.md` and `docs/audits/NEXT.md`. Edit and approve the plan, then paste the
body of `NEXT.md` into a **new** session. Every wave ends by writing the next `NEXT.md`.

**Repos already through the torture chamber** (those with a flat `docs/audits/audit-findings.md`
record): A0 finds those records, carries their refuted
and settled items forward, and schedules A1 **diff-scoped from the audited commit**, not from scratch. A full A1
is scheduled only if more than 40 % of the code changed since, the record predates the current Go minor, or it
had no skeptic stage. Legacy files are never moved; new runs go in dated folders beside them
([A0 §1](A0-audit-planner.md#1-prior-records)).

**Unattended**: the owner pre-approves live targets, credentials and spend in the A0 plan; each wave is still a
fresh session; issues are drafted, not filed; nothing is pushed or tagged ([conventions §9](conventions.md#9-sessions-and-the-hand-off)).

## Agents and manuals

| File | Status | Used by |
|---|---|---|
| [agents/least-code.md](agents/least-code.md) | v1 | A1-A+B, B2, A7, A8, L2, every fix |
| [agents/audit-lens.md](agents/audit-lens.md) | new | every finding lens in A1-C, A1-D, A3–A7 and B0: read-only, one lens per agent, standard finding form, coverage statement |
| [agents/audit-skeptic.md](agents/audit-skeptic.md) | v1 | superseded by v2 in this suite; kept for older prompts |
| [agents/audit-fixer.md](agents/audit-fixer.md) | v1 | superseded by v2 in this suite; kept for older prompts |
| [agents/audit-skeptic-v2.md](agents/audit-skeptic-v2.md) | new | every skeptic: fixed verdict format, tool-call budget, batch mode for LOW, lens mode |
| [agents/audit-fixer-v2.md](agents/audit-fixer-v2.md) | new | every fix: repo gate script, fails-before-fix test, least-code rung in the commit, format code refused |
| [agents/gate-reviewer.md](agents/gate-reviewer.md) | new | B2: fresh-context diff review, capped |
| [manuals/claude-code-reasoning-go.md](manuals/claude-code-reasoning-go.md) | v1 | the Go coding manual: execution-based verification plus a Go risk ledger; copied into a Go repo's `.claude/CLAUDE.md` |
| [manuals/claude-code-reasoning-rust.md](manuals/claude-code-reasoning-rust.md) | new | the Rust coding manual: what still goes wrong after it compiles; copied into a Rust repo's `.claude/CLAUDE.md` |
| [manuals/claude-code-reasoning.md](manuals/claude-code-reasoning.md) | new | the same pipeline, language-neutral: for a repo in any other language, or as an account-wide default |
| [manuals/lang/go.md](manuals/lang/go.md) · [rust.md](manuals/lang/rust.md) · [swift.md](manuals/lang/swift.md) · [python.md](manuals/lang/python.md) · [typescript.md](manuals/lang/typescript.md) | new | language parts: only the traps, checks and tells of one language, loaded when a matching file is opened |
| [manuals/claude-reasoning.md](manuals/claude-reasoning.md) | v1 | the conversational reasoning manual (no repo or shell assumed): design interviews, analysis |

The manuals need no v2: the audit-specific discipline (refute by default, budgets, coverage statements) lives in
conventions and the agents, where it applies only to audit work. The agents follow the owner's model split:
Sonnet for lenses, skeptics, fixers and the gate reviewer; the reasoning model orchestrates. To use the new
agents as typed subagents, copy them into `~/.claude/agents/` (or a repo's `.claude/agents/`).

### Installing a manual, including in a repo with several languages

The method is the same in every language, so load it once: **one main manual, plus a part for each other language.**

| Repo | main manual, in `.claude/rules/manual.md` or `.claude/CLAUDE.md` (always loaded) | `.claude/rules/` (loaded when needed) |
|---|---|---|
| mainly Go | `claude-code-reasoning-go.md` | the `lang/` part for each other language |
| mainly Rust | `claude-code-reasoning-rust.md` | the `lang/` part for each other language |
| anything else | `claude-code-reasoning.md` | the `lang/` part for each language used |

Never load two main manuals, or a language's full manual together with its own part: they repeat each other.
For example, a Go repo with some Rust takes the full Go manual and `lang/rust.md`. Each part starts with a `paths:` list, and Claude Code loads
it when it opens a matching file with its read, write or edit tools. Copy the files rather than linking them:
Claude Code does not load a part through a link that points outside the repo. To have the parts in every project,
put them in `~/.claude/rules/` instead. Other agents may ignore `paths:`; tell them which part to read.
Step-by-step setup with examples is in the [user guide](docs/userguide.md). (On-demand loading was *verified* for all
five parts from `~/.claude/rules/` on Claude Code 2.1.358; for a repo's own `.claude/rules/` it is *reported*, from the
[memory docs](https://code.claude.com/docs/en/memory).)

## Follow-ups

- Recalibrate the budgets in conventions §2 after the first two runs, using the run headers' "used" figures
  and `docs/gates/b2-tally.md`.
- Optionally port a headless wave runner; this suite runs wave by wave from `NEXT.md`.

## Licence

Apache License 2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE). To report a security problem, see
[SECURITY.md](SECURITY.md).
