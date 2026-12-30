# Architecture

## Shape of the system

There is no program here. The suite is a set of documents, the agent is the runtime, and files are the only
state.

```
        this repo (read only)                          the target repo
  ┌──────────────────────────────┐            ┌──────────────────────────────┐
  │ passes      D · B · A · L    │            │ source, tests, docs          │
  │ conventions rules, the gate  │            │                              │
  │ toolchains  commands         │            │ docs/audits/<date>-<PASS>/   │
  │ agents      roles            │            │ docs/audits/NEXT.md          │
  │ manuals     how to work      │            │ docs/gates/                  │
  └──────────────┬───────────────┘            └───────▲──────────────┬───────┘
                 │ read                         write │              │ read
                 ▼                                    │              ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ main session: plans, assigns, ranks, writes the record                   │
  │    ├──▶ audit-lens / least-code   find       (no edit tools)             │
  │    ├──▶ audit-skeptic-v2          disprove   (no edit tools)             │
  │    └──▶ audit-fixer-v2            repair     (own git worktree)          │
  └──────────────────────────────────────────────────────────────────────────┘
```

(`least-code` is the exception in the diagram: its definition does not restrict its tools, so in a finding pass
it is report-only by instruction.)

## The parts

| Part | Holds | Changes when |
|---|---|---|
| **Passes** (`D0`–`L4`) | what to look for, in what order, and what to write | the method for one concern changes |
| **[conventions.md](../conventions.md)** | everything the passes share: placeholders, budgets, finding form, fixing rules, the gate | a rule changes for every pass |
| **[toolchains.md](../toolchains.md)** | the command for each capability, per language | a tool or a language changes |
| **[agents/](../agents)** | roles with a fixed output, a model and a tool list | a role changes |
| **[manuals/](../manuals)** | how to work in a language, for whoever writes the code | a language's traps change |
| **[AGENTS.md](../AGENTS.md)** | the way in for an AI agent | a file it names moves |

A pass says *what*, conventions say *how*, toolchains say *with which command*. A pass links to a shared rule and
does not repeat it, so there is one place to change it. The [README](../README.md#who-owns-what) also gives each
kind of problem one owner, so that two passes do not report the same thing.

## The path of a finding

```
 lens ──▶ candidate ──▶ skeptic ──▶ CONFIRMED ──▶ fix, or issue ──▶ gate ──▶ record
                           │
                           ├──▶ PLAUSIBLE    fixed in B2 and A7 if small, otherwise an issue
                           ├──▶ DELIBERATE   recorded with who decided it
                           └──▶ REFUTED      recorded, and not raised again without new grounds
```

1. **Find.** A lens reads its share of the code and returns candidates in one form: claim, grounds, warrant,
   rebuttal, fix. The rebuttal is the finder's own "when would I be wrong".
2. **Rank.** The main session sorts candidates by severity and spends skeptics from the top. A minor one shares a
   skeptic; a critical one gets three.
3. **Disprove.** The skeptic gets the claim and the code, never the finder's reasoning, so that it can't simply be
   persuaded. Serious correctness and security claims must be reproduced in a copy of the repo.
4. **Fix.** One finding, one commit, in a separate worktree. A behaviour fix shows its test failing first.
5. **Gate.** A fast check on each commit, and the full [gate](../conventions.md#7-the-gate) on each batch.

Candidates left over when the skeptics run out are recorded as UNVERIFIED. They are neither dropped nor acted on.

## Sessions and hand-offs

Work is split into [waves](../README.md#the-order), one fresh session each. A session that wrote the code, or ran
the wave before, tends to recognise its own choices instead of checking them.

Nothing passes between sessions in conversation. Each wave ends by writing `docs/audits/NEXT.md` in the target
repo, a complete prompt for the next one. If the next wave would need something said only in chat, the record is
incomplete. This also makes a run easy to pause, review or hand to someone else.

## What reaches the agent's context

The suite is about 3,600 lines, so it is not loaded whole. A pass needs itself, the conventions and the rows for
its language. Manuals are installed in the target repo: one main manual that is always present, and short
[language parts](../README.md#installing-a-manual-including-in-a-repo-with-several-languages) that load when a
matching file is opened.

## What is enforced, and what is only asked

| Rule | Held by |
|---|---|
| finder, skeptic and gate reviewer do not edit files | their tool list has no edit or write tool |
| ...and do not change files through the shell | instruction only |
| fixes stay out of the main working tree | git worktrees, when the main session sets them up |
| code meets the gate | the target's `hack/gate.sh` and CI, if it has them; otherwise instruction |
| budgets, one round per pass, honest coverage statements | instruction only |
| releases, pushes and visibility changes wait for the owner | instruction, plus your own permission settings |

Anything that must never happen belongs in your tooling (permissions, branch protection, CI), not in a prompt.

## Trade-offs

- **Prompts, not a program.** Easy to read, change and carry between tools. The price is that a rule can be
  misread, and that nothing counts the hours for you.
- **Skeptics cost tokens.** They are spent by severity, because checking every minor finding individually was one
  of the things that made earlier runs take days.
- **Default to innocent.** Some real problems will be thrown out for lack of proof. That is accepted, because a
  report full of false alarms stops being read.
- **One round.** Coverage comes from dividing the code up front, not from repeating the audit until it is quiet.
- **Go first.** Passes name Go commands and other languages translate through toolchains. That is simpler than five
  copies of each pass, and a little less direct for everyone else.

## Extending it

- **A new language:** a section in toolchains, a gate list in conventions, a part in `manuals/lang/`.
- **A new kind of problem:** first check the [ownership table](../README.md#who-owns-what). Add a pass only if
  nobody owns it.
- **A changed agent:** a new file with a version suffix, because older prompts use the old one.

The editing rules are in [AGENTS.md](../AGENTS.md#editing-this-suite).

*More:* [Introduction](introduction.md) · [Executive summary](executive-summary.md) · [README](../README.md)
