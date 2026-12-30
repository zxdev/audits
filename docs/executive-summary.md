# Executive summary

**Audits** is a set of written procedures that an AI coding agent follows to design, build, review and release
software. It is aimed at teams and individuals who let AI write a lot of code and need a dependable way to find
out whether that code is any good.

| | |
|---|---|
| **What it is** | Markdown files: 21 prompts, 5 current agent definitions, manuals for 5 languages, shared rules |
| **Runs on** | Claude Code; other agents that read Markdown can follow the prompts, but not the automatic parts |
| **Languages** | Go in depth; Rust, Swift, Python and TypeScript have commands, checks and manuals |
| **Installs** | Nothing required. The agents and manuals are copied into place if you want them |
| **Licence** | Apache-2.0 |
| **Status** | Early (see *Maturity*) |

## The problem

AI writes code faster than people can review it, and passing tests do not close the gap. In two builds that
finished with every automatic check passing, a first full audit still confirmed **61 distinct problems**. Mostly
they were documents that no longer matched the code, unnecessary or duplicated code, and error cases nobody had
tested ([the counts](../B1-build-prompt-template.md)).

Asking an AI to "review this" has the opposite failure: a long, confident list in which the real problems are
mixed with wrong ones, and no word on what was not looked at.

## The approach

1. **Look for one kind of problem at a time.** Separate agents each take one subject and one part of the code.
2. **Try to disprove every finding.** A second agent, which is not shown the first one's reasoning, argues against
   it. If in doubt, the finding is dropped.
3. **Fix under control.** One problem per commit. A change in behaviour needs a test that failed before the fix.
4. **Stop on time.** Each pass has a limit on agents and hours. What was not read is reported, not hidden.
5. **Keep a record.** Results live in the audited project, so the next audit starts from the last one.

## What it covers

| Stage | What you get |
|---|---|
| **Design** | a guided interview, a roadmap, a scope with testable promises, a project skeleton |
| **Build** | a build prompt, checked before it runs, and an independent review at the end of each phase |
| **Audit** | correctness, documents, security, dependencies, silent failures, stored formats, missing work, test quality |
| **Release** | test hardening, performance, live and multi-machine tests, and a release checklist |

## Cost

Targets are about one day (8 hours) of agent time for a small project, two for a medium one and three for a large one, not
counting time spent waiting for you. It uses many agents, so token use is much higher than for a single review.
Small, low-risk projects take a shorter route, and a quick read-only mode exists.

## Maturity

**Established**
- The commands for each language were mostly run while the tables were written. The exceptions are marked on the
  [toolchains](../toolchains.md) page.
- The finder agent's instructions had one trial, on a small Go library. It stayed inside its limits and changed
  nothing, and its most serious finding was confirmed by hand.

**Not established**
- No complete run of this version, from plan to release, is recorded here yet.
- The time targets and limits are starting estimates, to be corrected after the first real runs.
- Go is the most developed. The passes name Go commands, and other languages use an equivalents table.
- The project skeleton prompts cover Go and Rust only.

## Risks

- **It relies on an AI following instructions.** Finder and reviewer agents are given no editing tools, but they
  can run shell commands, and the budgets are rules rather than hard limits. Work on a branch and read the diff.
- **A clean report is not proof.** It means that nothing was found in the parts that were read.
- **Some steps need a person.** Releases, security changes, format changes and public issues wait for the owner.

## Where to start

Pick one small project you know well and run the planner, [A0](../A0-audit-planner.md). It only writes a plan. You
approve or change that before anything else happens.

*More:* [Introduction](introduction.md) · [User guide](userguide.md) · [Architecture](architecture.md) · [README](../README.md)
