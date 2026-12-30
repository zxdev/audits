# L4 — Release

Ship `<VERSION>` of `<REPO>`: pre-flight, tag, notes, reproducible artifacts, notices, metadata, publish, and
verify what was published. Irreversible steps (a pushed tag, a release, a visibility flip) need the owner's
sign-off at every tier, even in an otherwise unattended run.

## 0. Pre-flight (any red blocks the release)

1. The extended gate ([conventions §7](conventions.md#7-the-gate)) on a clean tree synced with `main`.
2. [A1](A1-torture-chamber.md) **diff-scoped** from the last A1 run's head: the passes since moved the
   code. Skip only if that diff is docs and tests alone, and say so. This is the standing exception to the
   re-run threshold ([conventions §2](conventions.md#2-tiers-budgets-and-stop-rules) rule 2) and runs under
   the "any other pass" budget, as do steps 3 and 4.
3. [A4](A4-supply-chain.md) refreshed: advisories published since its run; `go mod tidy -diff` clean;
   `govulncheck` clean or every finding triaged.
4. [A7](A7-gap-audit.md) diff-scoped if the fixes since its run were large (more than about 15 % of a shard).
5. The exported API diffed against the last tag ([toolchains](toolchains.md#go)): every change is in the notes.

## 1. Version and tag

- **v0 policy**: tags start at `v0.1.0` and never leave `v0` (Go puts `/vN` in the import path at v2+, which
  rewrites every import; v0 carries no stability promise). **Patch** for fixes; **minor** for everything
  else, including breaking changes. A breaking change is allowed and must be called out with a migration step;
  a *silent* break is the blocker. A repo grandfathered at `v1.x` by an earlier policy releases
  `v1.y.z` and never cuts v2; no new repo joins that set. State which bump and why.
- An **annotated** tag on the release commit, with the repo's configured identity (no `user.email`
  override): `git tag -a <VERSION> <sha> -m "…"`. Push the tag by name only when the owner says.
- `gh release create <VERSION> --latest --title "…" --notes-file …`.

## 2. Notes

Grouped **breaking / fixes / additions**, each line traceable to a PR or commit, migration steps called out,
and a verification block (which gate ran, its result, the A1 diff run's result).

## 3. Reproducible build (binaries)

`-trimpath`, `-buildvcs=true`, the toolchain pinned by `go.mod`, `-ldflags "-X main.version=<VERSION>"`,
`CGO_ENABLED=0` unless cgo is required. Build twice from two clean checkouts and compare hashes
([toolchains](toolchains.md#go)). Record the exact command in the release record. The build script refuses a
dirty or untagged tree.

## 4. Container image (if shipped)

Multi-stage to distroless or scratch, non-root, minimal. Build from a **`git archive` context, never the
working tree** (stray files and large trees must not enter it). Tag with `<VERSION>`, record the digest, pin
the base image by digest, scan it, and copy `THIRD-PARTY-NOTICES` to `/THIRD-PARTY-NOTICES` in the image.

## 5. Third-party notices

A **distributed binary** (release asset, image, deployed artifact) that compiles in third-party or
third-party-*derived* code carries that code's attribution duty: BSD, MIT, ISC and Apache-2.0 require the
copyright notice and licence text to travel **with the binary** (BSD-3 clause 2). This applies while the repo
is private; it is about redistribution, not source visibility.

- Ship `THIRD-PARTY-NOTICES` (one stanza per component: name, upstream, copyright line, full licence text),
  built from [A4](A4-supply-chain.md)'s licence matrix, with every release asset and in every image.
- The SBOM lists; it does not reproduce notices. Ship both.
- A library never shipped as a binary keeps the upstream notice in the derived source files and a root
  `THIRD-PARTY-NOTICES` its consumers propagate; the duty then sits with whoever ships the binary that imports
  it, transitively.
- The Go standard library is BSD-3: a Go binary carries the Go licence text in its notices.

## 6. Going public

A blocker for the visibility flip; a leaked private name cannot be un-published.

- **Private-name screen.** Build the org's public set (`gh repo list <ORG> --json
  name,visibility`), then grep every tracked file (README, `docs/`, comments, scripts, `go.mod`, nested
  modules) for private repo names, internal project names and internal hosts:
  `git ls-files -z | xargs -0 grep -inE 'github.com/<ORG>/(<private1>|<private2>)|\b(<internal names>)\b'`.
  Also **issue and PR titles and bodies** (`gh issue list --state all --json title,body`, `gh pr list
  --state all --json title,body`) and **commit messages** (`git log --all --format=%B`), which ship with the
  repo. Every `require` of an org module must resolve to a public module. Re-scan until zero hits; check the
  tag's tree, not only `main`, and cut a fresh patch if the current `latest` predates the scrub.
- **Licence**: private repos carry no `LICENSE`; on going public add Apache-2.0, copyright holder = your legal entity's registered name, and confirm GitHub's detected licence matches. Third-party attribution (§5) is a separate duty.
- **Security policy**: `SECURITY.md` and private vulnerability reporting enabled once the repo exists publicly.

## 7. Metadata and protection (every release)

- Description matches the module's one-line tagline; homepage is the pkg.go.dev page.
- Topics per your org's topic vocabulary: verify the family topic and exactly one role topic (never removed);
  public repos add descriptive ones (`go`, `golang`, a domain, `zero-dependency` only when `go.mod` has no
  `require`).
- Default branch `main`; rulesets by tier (every repo: the CI check and an issue-linked-PR check required, no
  force-push, no bypass; a higher-risk tier adds one non-author review with a named bypass team). Never a review rule with an empty bypass list.

## 8. Publish and verify

- **Module**: the tag is the publish. Verify from a clean environment: `go install <module>/cmd/…@<VERSION>`
  (or `go get` in a throwaway module) and run it.
- **Image**: `docker run` the published tag and smoke it.
- **SBOM** for the shipped module only (nested `bench/`, `_ref/`, `example/` modules never ship), attached
  to the release.
- **Assets**: download each from the release, check `SHA256SUMS`, run one.

## Output

`<RUN>/release-<VERSION>.md`: conventions header; pre-flight results; the bump and why; the notes; the exact
build, tag and publish commands; image digest; notices shipped; metadata set; post-publish verification;
and a one-line **rollback** (how to retract the tag, deprecate the version, and repoint `latest`).
