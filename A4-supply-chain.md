# A4 — Supply chain

What `<REPO>` pulls in, from where, under what licence, and whether any of it is reachable by a known
vulnerability. Mostly mechanical: run it beside A1 in wave 1, and again, refreshed, in the release pre-flight
(advisories are published after the first run). A stdlib-only module is a 10-minute run (§1 and §2 only).
Commands in [toolchains](toolchains.md); budget the "any other pass" row, halved. The commands named below are
Go's; on another stack use its row for the same capability. Where the stack has no advisory tool (Swift), look up
each linked package by hand and say so.

## 1. Module hygiene

- `go mod tidy -diff` on a clean tree: no diff. `go mod verify`: all modules match.
- The graph: `go list -m all`; separate **direct** from indirect. A small direct set is the goal; each
  direct dependency has a one-line reason someone could check.
- **Zero-dep claim**: a repo that says stdlib-only (README, build prompt, or `go.mod` with no `require`)
  must show only its own and `github.com/<ORG>/*` packages in `go list -deps` of the root
  ([toolchains](toolchains.md#go)). A stray dependency is a finding.
- **Nested modules** (`bench/compat/`, `_ref/<x>/`, `example/<x>/`, a tool with its own `go.mod`) are
  audited on their own terms and expected to carry dependencies; confirm the root never imports them and
  that they never ship ([L4](L4-release.md)).
- Every `replace` and `exclude` explained; nothing floating; `GOPRIVATE` set for private modules and the
  checksum database on for public ones.

## 2. Vulnerabilities

`govulncheck ./...` per module. Report each finding with the affected symbol and whether it is **reachable**
(govulncheck's call graph). Reachable → a fix (upgrade, or the owner's decision to accept with a reason).
Imported but unreachable → one line, no issue. Note the Go toolchain version against toolchain advisories.

## 3. Licences

For every module that is actually built in (`go list -deps -f '{{with .Module}}{{.Path}} {{.Version}}{{end}}'
./... | sort -u`, not the larger `go list -m all`): licence → compatible with `<REPO>`'s own licence and its
distribution? Flag copyleft and non-commercial. Separate **code** from **data** (feeds, rule sets, MMDBs,
embedded tables): data licences are the ones that bite. Note any third-party-derived source in the tree
(a port or adaptation counts) and whether its notice is kept in the file. This matrix is the input to L4's
`THIRD-PARTY-NOTICES` and SBOM; A4 does not write those.

## 4. Build and CI surface

- Workflows: third-party actions pinned to a full SHA; `permissions:` least privilege; no secret echoed;
  `pull_request_target` absent or justified ([toolchains](toolchains.md#shell-ci-containers)).
- Fetched binaries or scripts in build steps (`curl | sh`, downloaded tools): pinned by checksum or removed.
- Dependencies that run code while building (Rust build scripts and proc macros, npm install scripts, Swift
  plugins and macros) or ship a prebuilt binary: list them, and read what they run.
- `.gitignore` / `.dockerignore` keep secrets and large trees out of any build context.

## Output

`<RUN>/supply-chain.md`: conventions header; the graph (direct with reasons, count of indirect); govulncheck
with reachability; the licence matrix with flags; CI findings; a ranked action list (remove / replace / pin /
upgrade). Report-only: changing a dependency is ask-first. The refresh run in pre-flight writes only what
changed since this file.
