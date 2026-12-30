# Prompt — scaffold a Go repo (house skeleton)

For a Rust repo, start from [D3 for Rust](D3-scaffold-rust.md), which builds on this page.

Bring the repository in the **current working directory** into conformance with the house Go skeleton below.
Create anything missing; never overwrite existing content, extend it. When done, print a tree of what now
exists and a short **created vs. already-present** list so the change is auditable.

This is the step between an approved scope ([D2](D2-scope.md)) and the build prompt
([B1](B1-build-prompt-template.md)): scope → scaffold → build prompt → [B0](B0-build-prompt-review.md) → build.
The scaffold holds the structure the build and the audit suite write into; it holds no behaviour and invents no
content.

Substitute throughout:

- `<name>`: the repo's own name, the base name of its directory (derive it, don't ask).
- `<org>`: your VCS org (`<ORG>` in [conventions §1](conventions.md#1-placeholders)); `<module>` = `github.com/<org>/<name>`.

## Repo identity

- **Repo name = the base name of the repo's directory.** A folder at `.../<name>` is the repo `<name>`.
- **Module path = `<module>`**, set in `go.mod`. It is free exactly once: it cannot change without rewriting
  every import.
- **The root Go package is named `<name>` and is the importable library**; its binaries import it.
- Go only. A repo in another language is a layout decision for the owner, not something this prompt invents.

## Layout

Create dirs that are missing; leave populated ones untouched.

```
<name>/
├── *.go, *_test.go          # the library: a flat package at the root, tests beside the code
├── go.mod / go.sum          # module <module>
├── README.md                # the index: positioning, data-flow sketch, grouped doc links, layout table, stage
├── .gitignore               # below
├── .claude/CLAUDE.md        # copy of manuals/claude-code-reasoning-go.md, unless one exists; local, gitignored
├── hack/gate.sh             # the commit gate: conventions §7, fail-closed
├── .github/
│   ├── CODEOWNERS           # a real owner for the tree, sensitive paths to a required owner
│   └── workflows/           # ci.yml (the gate) and pr-issue-link.yml (a PR must close an issue)
├── pkg/<subpkg>/            # internal sub-packages, only as the library outgrows one package
├── app/<name>/main.go       # the primary program: thin main, parse flags, wire the library, run
├── cmd/<tool>/main.go       # accessory tools, one dir per tool
├── build/
│   ├── <name>               # TRACKED build script: build, package, install
│   └── install/ bin/ host   # build OUTPUT and local deploy target: gitignored
├── docs/
│   ├── introduction.md      # one evocative page: what the product is, and what its name means
│   ├── executive-summary.md # what it is and why
│   ├── architecture.md      # subsystems, data flow, trade-offs
│   ├── userguide.md         # flags, wire/file formats, operations
│   ├── design/              # scope.md and decisions.md: the approved scope lands here first
│   └── plan/                # working plans: LOCAL ONLY, gitignored
└── example/
    ├── README.md            # table of examples + the command that runs each
    └── <topic>/main.go      # one runnable program per way to use the repo
```

`docs/gates/` and `docs/audits/` are not scaffolded: the build writes the first
([B1 §8](B1-build-prompt-template.md#8-the-gate-report)) and the audit suite the second
([conventions §3](conventions.md#3-the-run-folder-and-the-report)).

**Code layers.** The root package is the library (public, importable, no `main`, one concern per file).
`pkg/<subpkg>/` is where it splits once it outgrows one package; sub-packages import the root, never the
reverse. `app/<name>/` is the primary program, `cmd/<tool>/` the accessory tools, `example/<topic>/` the
runnable demos. **`build/<name>`** is the one tracked thing in `build/`: it cross-compiles `app/<name>` for
`linux/amd64` with a `git describe` version stamp, generates the service unit and a self-contained installer,
packages them into `<name>.tgz`, and given a host (`user@host`, or a `build/host` file) copies the package over
and runs the installer. Invocation `build/<name> [--cli|--server] [user@host]`; model it on a build script from one of your existing repos.
`build/install/` is wiped on every run.

## .claude/CLAUDE.md (copy, don't author)

A copy of [manuals/claude-code-reasoning-go.md](manuals/claude-code-reasoning-go.md) (this prompt scaffolds Go; [D3 for Rust](D3-scaffold-rust.md)
takes the Rust manual, and any other language the
language-neutral [manuals/claude-code-reasoning.md](manuals/claude-code-reasoning.md) plus its part from `manuals/lang/`), unless
`.claude/CLAUDE.md` already exists, in which case leave it untouched. Fill in only the marked **Context** sentence
for this repo; no other edits, no summarising. `.claude` is
gitignored, so the copy stays local.

## License

**A private repo carries no `LICENSE`**: unlicensed means all rights reserved, which is what an internal repo
wants. The scaffold ships no `LICENSE`, `NOTICE` or README license section. Apache-2.0 is added only when the
repo goes public, by [L4 §6](L4-release.md#6-going-public), together with the private-name screen. Vendored or
ported third-party code keeps its upstream license and is attributed in a root `NOTICE`. No per-file headers.

## Documentation layer (the required set: headings now, content in the phase that builds it)

Each page is created with its headings, a status line and the intent taken from the approved scope. **A scaffold
invents no content**: a page about code that does not exist yet is written from memory, which is where doc drift
starts ([B1 §2](B1-build-prompt-template.md#2-rules), rule 1), so each page is filled in the build phase that
builds what it describes. `README.md` and `introduction.md` can be written in full from the scope.

| File | Contents |
|---|---|
| `README.md` (root) | **The index.** One-line positioning; an ASCII data-flow sketch; grouped links to every doc (*Start here* → introduction + executive summary / *Deep dive* → architecture / *Operations* → userguide / *Examples* → example/README); a **Layout** table mapping each root `.go` file and package → its purpose; the lifecycle stage reached. |
| `docs/introduction.md` | **One evocative page:** what the product is and what the name means. **The title must pop**: an H1 that carries the name's metaphor (`# <name> — <evocative phrase>`), never a bare `# Introduction`, optionally a one-line *italic tagline*. Lead with the metaphor, then *what it actually is* in one hard paragraph, then the capability nobody else has, then the honest scope of control the operator keeps. Prose, not tables; it may be lyrical and still may not overstate. End with a *Read next* link row. |
| `docs/executive-summary.md` | What it is and why it exists; leadership-readable. |
| `docs/architecture.md` | Subsystems, data flow, design trade-offs. |
| `docs/userguide.md` | Flags, wire/file formats, day-2 operations. |
| `docs/design/scope.md` | The approved [D2](D2-scope.md) scope, committed as the repo's design record. |
| `docs/design/decisions.md` | The decisions ledger: what was chosen, by whom, when. The build prompt tells the builder not to re-open them. |
| `example/README.md` | Table of every example + the command that runs it. |

## .gitignore

```gitignore
# Test binary, built with `go test -c`
*.test

# Editor/IDE
.vscode/
.claude

# macOS
**/.DS_Store
**/~*

# transient work dirs
_bin/
_dev/
sandbox/
install/
testdata/

# working plans stay local; the rest of docs/ is committed
docs/plan/

# binaries built at repo root
/<name>

# build/ tracks only the build script (build/<name>); its output is not tracked
build/install/
build/bin/
build/host
```

Add one `/<binary>` line per binary built at the repo root. `testdata/` is ignored here for scratch only: a
repo whose goldens live in `testdata/` ([A6](A6-format-compatibility.md)) removes that line and tracks them.

## The gate, CI and the merge rule

- **`hack/gate.sh`**: the commit gate, executable, fail-closed (a missing tool or a step that cannot run is
  red, never a skip). It runs **every step of [conventions §7](conventions.md#7-the-gate) that applies**, with
  tool versions pinned in the script rather than `@latest`, so a gate never starts failing with no change in
  the repo. Conventions §7 makes a shorter gate a finding.
- **`.github/workflows/ci.yml`**: the required check, job `ci`, running the same steps (or the same file) at the
  same tool versions. A repo-specific check (a large-blob guard, a
  fixture check) is its own workflow.
- **`.github/workflows/pr-issue-link.yml`**: fails a PR whose body lacks `Closes/Fixes #N`.
- **`.github/CODEOWNERS`**: default the tree to a **real, existing** owner (a user or a team that resolves:
  `gh api orgs/<org>/teams/<team>`). A team that does not resolve cannot supply a code-owner approval, so with
  `require_code_owner_review` on, the repo's PRs could never merge. Send sensitive paths (crypto, migrations,
  release tooling) to a required owner.
- **Labels.** Bootstrap the label set at scaffold time (`gh label create` per label).
  It must include every label the audit suite files under and A0 checks for
  ([conventions §8](conventions.md#8-issues)): `type:audit`, `type:test`, `type:chore` and the `sev:*` set, spelled as conventions §8 spells them.
- The rulesets that require `ci` and `pr-issue-link` are applied at release
  ([L4 §7](L4-release.md#7-metadata-and-protection-every-release)).

## Standing conventions

- Module org is `<ORG>`; sibling `<ORG>/*` modules are first-party and may be depended on freely.
  Standard library before any dependency; propose a third-party dependency as a labelled option first
  (`golang.org/x/*` is usually fine, but ask). Builds use `GOWORK=off GOPRIVATE=github.com/<ORG>`.
- No attribution lines or tags in code, commits or docs.
- Version tags start at `v0.1.0` and **never advance off `v0`** (v2+ forces a `/vN` import-path suffix that
  rewrites every import). A repo already at `v1.x` follows
  [L4 §1](L4-release.md#1-version-and-tag); a new repo never starts there.
- Workflow: the initial scaffold commits on `main`; after that every change is **issue → branch off `main` →
  commit per phase → PR that closes the issue → merge on green CI** per your org's merge rule (tiered by blast radius is the practice
  here: self-merge on green CI for low-risk repos, one non-author approval for high-risk ones). No PR without a `Closes`/`Fixes`. Human sign-off is for releases,
  security and irreversible changes, not routine merges.

## Output

After scaffolding, print (1) a `tree`-style listing of the resulting skeleton and (2) a two-column **created vs.
already-present** list for every path in the layout above. Then name the next step: the build prompt, written
from [B1](B1-build-prompt-template.md) and reviewed by [B0](B0-build-prompt-review.md) in a fresh session.
