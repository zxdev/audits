# User guide

How to set up a project, and how to run your first audit. Commands are for macOS and Linux.

- [Set up your machine, once](#set-up-your-machine-once)
- [Set up a project](#set-up-a-project)
- [Example: a Swift app](#example-a-swift-app)
- [Example: a Go service with some Rust](#example-a-go-service-with-some-rust)
- [Run your first audit](#run-your-first-audit)
- [Start a new project](#start-a-new-project)
- [Update or remove](#update-or-remove)
- [When something looks wrong](#when-something-looks-wrong)

## Set up your machine, once

Get the suite, and tell your shell where it is. Put the `export` line in your `~/.zshrc` or `~/.bashrc` to keep it.

```sh
git clone https://github.com/zxdev/audits.git ~/audits
export AUDITS=~/audits
```

Install the agents and the language parts for every project on this machine. `-n` never overwrites a file you
already have.

```sh
mkdir -p ~/.claude/agents ~/.claude/rules
cp -n "$AUDITS"/agents/*.md ~/.claude/agents/
cp -n "$AUDITS"/manuals/lang/*.md ~/.claude/rules/
```

The language parts now look after themselves. Open a Swift file and the Swift part loads; open a Python file and
the Python part loads; otherwise they stay out of the way. For many small projects this is all you need.

## Set up a project

For a project where you want the full method, add **one** main manual.

**1. See which languages it uses.**

```sh
git ls-files | grep -oE '\.(go|rs|swift|py|tsx?|jsx?)$' | sort | uniq -c | sort -rn
```

**2. Pick the main manual by the top line.**

| Mostly | Main manual |
|---|---|
| Go | `claude-code-reasoning-go.md` |
| Rust | `claude-code-reasoning-rust.md` |
| anything else | `claude-code-reasoning.md` |

**3. Copy it in.** Use the file name from step 2.

```sh
mkdir -p .claude/rules
cp "$AUDITS"/manuals/claude-code-reasoning.md .claude/rules/manual.md
```

It goes in `rules/` and not in `CLAUDE.md`, so a `CLAUDE.md` you already have is left alone. A rule file with no
`paths:` list loads at the start of every session.

**4. Fill in the Context sentence** near the top of `.claude/rules/manual.md`: what the code faces, and who relies
on it. It is the only line you need to edit.

**5. Check it.** Start a new Claude Code session in the project, open a source file with it, and ask:

```text
Which rules and manuals are loaded? List their titles.
```

You should see the main manual, and the part for that file's language.

**Working with other people?** Your personal `~/.claude/rules/` does not reach them. Copy the parts the project needs
into its `.claude/rules/` as well, and commit that folder. (Projects made with [D3](../D3-scaffold.md) ignore
`.claude` in git, so remove that line first.)

**Rather not do it by hand?** Ask Claude Code, from inside the project:

```text
Read ~/audits/docs/userguide.md, "Set up a project", and do steps 1 to 4 for this repo.
Suggest a Context sentence and let me approve it before you write it.
```

## Example: a Swift app

Step 1 prints something like this:

```text
  56 .swift
   2 .py
```

Mostly Swift, so it takes the general manual:

```sh
mkdir -p .claude/rules
cp "$AUDITS"/manuals/claude-code-reasoning.md .claude/rules/manual.md
```

The Context sentence might become:

> A macOS app for people running several terminal sessions at once. It reads local files it did not write, and losing
> a user's session is the worst thing it can do.

What Claude sees: the main manual always, the Swift part once it opens a `.swift` file, and the Python part only if it
touches one of those two scripts.

## Example: a Go service with some Rust

```text
 140 .go
  12 .rs
```

Mostly Go, so it takes the full Go manual:

```sh
mkdir -p .claude/rules
cp "$AUDITS"/manuals/claude-code-reasoning-go.md .claude/rules/manual.md
```

The Rust part arrives when a `.rs` file is opened. The short Go part will load too if you installed it for the whole
machine. It repeats some of the full manual, which costs a little context and does no harm.

## Run your first audit

Pick a small project you know well, with its work committed.

**1. Plan.** Start a new session in the project and say:

```text
Run ~/audits/A0-audit-planner.md for this repo.
```

It changes no code. It writes `docs/audits/<date>-A0/plan.md`: how big the project is, what is risky about it, which
passes are worth running and what each may spend.

**2. Read the plan, and change it.** Cross out what you don't need. This is the cheapest moment to save time.

**3. Run the first wave.** Open a **new** session and paste in the contents of `docs/audits/NEXT.md`. The first wave
looks for bugs, untrue documentation and needless code, and checks your dependencies. It works on its own branch.

**4. Look at the result.** `docs/audits/<date>-A1/audit-findings.md` starts with a one-screen summary and a table:

| Verdict | What it means for you |
|---|---|
| CONFIRMED | real: fixed on the branch, or filed as an issue |
| PLAUSIBLE | probably real, resting on something unproven that it names |
| DELIBERATE | the code is like that on purpose |
| REFUTED | a false alarm, kept so that it isn't raised again |

Read the coverage statement at the end as well. It says what nobody looked at.

**5. Merge, and repeat.** Merge the branch when you are happy with it. Each wave writes the `NEXT.md` for the one after.
Stop whenever you like; the record will still be there.

**Only want a quick look?** This changes nothing and gives you unproven leads:

```text
Run ~/audits/A1-torture-chamber.md with <MODE>=quick on this repo.
```

## Start a new project

| Step | Say this, in a new session |
|---|---|
| Talk the idea through | `Run ~/audits/D0-interview.md. I want to scope: <one line>.` |
| Create the skeleton: Go | `Run ~/audits/D3-scaffold.md in this directory.` |
| Create the skeleton: Rust | `Run ~/audits/D3-scaffold-rust.md in this directory.` |
| Write the build prompt | `Write a build prompt from docs/design/scope.md using ~/audits/B1-build-prompt-template.md.` |
| Check it before building | `Run ~/audits/B0-build-prompt-review.md on <path to the build prompt>.` |
| Build | give the finished build prompt to a new session |

Either skeleton installs its language's manual itself, as `.claude/CLAUDE.md`, so skip the project setup above.

## Update or remove

The installed files are copies, so pulling the suite does not change them. To update, copy again without `-n`. This
**overwrites** any edits you made to the installed copies:

```sh
git -C "$AUDITS" pull
cp "$AUDITS"/agents/*.md ~/.claude/agents/
cp "$AUDITS"/manuals/lang/*.md ~/.claude/rules/
```

A project's `manual.md` has your Context sentence in it, so compare before you replace it:
`diff "$AUDITS"/manuals/claude-code-reasoning.md .claude/rules/manual.md`.

To remove it, delete `.claude/rules/manual.md` from the project, and the files you copied into `~/.claude/agents/` and
`~/.claude/rules/`.

## When something looks wrong

| What you see | Likely reason |
|---|---|
| a language part doesn't load | Claude has not opened a matching file yet, or edited it only through a shell command. Files outside the folder the session started in may not match |
| no parts load at all | the file is a link and not a copy, or it lost the `---` lines at the top |
| "agent type not found" | the session started before the agents were installed: start a new one |
| two manuals say the same thing | a full manual is in both `CLAUDE.md` and `rules/`: keep one |
| an audit wants to start over | there is no earlier record in `docs/audits/`, or A0 judged it too old: the plan says which |
| it is taking too long | stop it. Ask for the coverage statement, then lower the budgets in the plan |

*More:* [Introduction](introduction.md) · [Architecture](architecture.md) · [README](../README.md)
