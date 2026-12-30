# AGENTS.md

Instructions for an AI coding agent working with this repo.

**What this is.** A set of Markdown prompts for designing, building and auditing *other* code repos. There is
no code to build or test here. You are either **running** a prompt against a target repo, or **editing** the
suite itself. Work out which before you start.

## Where to start

| Task | Read |
|---|---|
| audit an existing repo | [A0](A0-audit-planner.md) first, always; it decides which passes run |
| a quick read of an unfamiliar repo | [A1](A1-torture-chamber.md) with `<MODE>=quick` |
| plan something new | [D0](D0-interview.md) interview, then [D1](D1-roadmap.md) or [D2](D2-scope.md) |
| scaffold a repo | [D3](D3-scaffold.md) for Go, [D3 for Rust](D3-scaffold-rust.md) |
| write or review a build prompt | [B1](B1-build-prompt-template.md) to write, [B0](B0-build-prompt-review.md) to review |
| cut a release | [L4](L4-release.md) |
| anything else, or who owns a concern | [README](README.md) |

Each pass needs three files: the pass, [conventions.md](conventions.md) (placeholders, budgets, finding form,
the gate) and the target's stack in [toolchains.md](toolchains.md). Do not load the whole suite.

For the target's language, follow the matching manual: [Go](manuals/claude-code-reasoning-go.md),
[Rust](manuals/claude-code-reasoning-rust.md), or [any other](manuals/claude-code-reasoning.md). Read only one of
those. For files in any other language, also read that language's part: [Go](manuals/lang/go.md),
[Rust](manuals/lang/rust.md), [Swift](manuals/lang/swift.md),
[Python](manuals/lang/python.md), [TypeScript](manuals/lang/typescript.md).

## Running a pass

- Work in the target repo. Records go in **its** `docs/audits/`, never in this repo.
- Fill the placeholders ([conventions §1](conventions.md#1-placeholders)) before starting; label what you guessed.
- Stay inside the budget and stop rules ([conventions §2](conventions.md#2-tiers-budgets-and-stop-rules)). One
  round per pass. Say what you did not read.
- Label every claim *verified* (name the command), *reported* (name the source) or *inferred*.
- Report first. Change code only where the pass and [conventions §6](conventions.md#6-fixing) allow it, and run
  [the gate](conventions.md#7-the-gate) before each commit.
- Ask before anything that changes a security boundary, a stored or wire format, a public API or documented
  behaviour. Do not push, tag, release or change a repo's visibility without the owner's say-so.
- One fresh session per wave. Do not audit code in the session that wrote it.

## Editing this suite

- **One owner per rule.** Shared rules live in `conventions.md`, commands in `toolchains.md`. Passes link to
  them; never copy a rule or a command table into a pass.
- **Test a command before adding it**, or mark it *not run here*.
- Every relative link and `#anchor` must resolve. After renaming a file or a heading, search for the old name.
- Adding, renaming or removing a file: update the tables in [README.md](README.md), and this file if it is listed.
- Agent changes go in a new `-v2` file; the original stays, because older prompts use it.
- Keep it general: no private repo names, organisation names, hosts or personal paths. Use `<ORG>` and `<AUDITS>`.
  The one name used is zxdev, for the style itself ("the zxdev skeleton"); do not write "house style".
- No attribution lines in files or commit messages.
