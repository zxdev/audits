# Toolchains — the command for each capability

A pass names a capability ("run the fuzz targets", "profile allocations"); this page gives the command. Go is
the house stack; Rust has rows so a Rust repo is not stranded; shell and CI rows apply to every repo. The gate
itself is [conventions §7](conventions.md#7-the-gate). A stack not listed here: write its rows into the A0
plan, the same capabilities, with the source of each command (*reported*).

Every Go command runs with `GOWORK=off GOPRIVATE=github.com/<ORG>` (set `GOPRIVATE` only if the org has private modules). Never run `go clean -modcache`
(the module cache is shared and exported). Tools: `staticcheck`, `deadcode`, `govulncheck`, `benchstat`
installed with `go install …@latest` into `GOBIN` (a version the repo pins in `hack/gate.sh` or CI wins);
`shellcheck` and `actionlint` from the package manager (`brew install shellcheck actionlint`). Installing a
*tool* is not adding a dependency to the repo. macOS has no `timeout`: bound test runs with `go test -timeout`.

## Go

| Capability | Command |
|---|---|
| list non-test source with LOC (A0 shards) | `go list -f '{{.ImportPath}} {{.Dir}} {{join .GoFiles " "}}' ./...` then `wc -l` per package; or `git ls-files '*.go' ':!:*_test.go' \| xargs wc -l` |
| module graph, direct vs indirect | `go list -m all` · `go mod graph` · direct = `require` lines without `// indirect` |
| zero-dep assertion | `go list -deps -f '{{if not .Standard}}{{.ImportPath}}{{end}}' ./...` prints only the module's own packages and `github.com/<ORG>/*`; `go.mod` has no `require` block when the repo claims stdlib-only |
| module integrity | `go mod verify` · `go mod tidy -diff` |
| vulnerabilities with reachability | `govulncheck ./...` (call-graph reachable findings are the ones that matter); `govulncheck -show verbose ./...` for the imported-but-unreached list |
| licences | `go list -m -json all` for paths and versions; read each module's `LICENSE` in `$(go env GOMODCACHE)`; no tool replaces reading the file for data licences |
| dead code | `deadcode -test ./...` (whole program from `main` and tests); `deadcode -whylive=<pkg.Func> ./...` to explain a survivor |
| unread flags | `grep -n 'flag\.\(String\|Int\|Bool\|Duration\|Var\)' -r --include='*.go' .` then grep each variable for a read |
| race | `go test -race -count=1 ./...` (`-count=1` defeats the test cache) |
| coverage per package | `go test -count=1 -coverprofile=cover.out ./...` · `go tool cover -func=cover.out` |
| fuzz targets | `go test -list '^Fuzz' ./...` · run one: `go test -run='^$' -fuzz='^FuzzX$' -fuzztime=30s ./pkg` (one target per invocation) |
| benchmarks | `go test -run='^$' -bench=. -benchmem -count=10 ./pkg > new.txt` · compare: `benchstat old.txt new.txt` |
| CPU profile | `go test -run='^$' -bench=BenchmarkX -cpuprofile=cpu.out ./pkg` · `go tool pprof -top -nodecount=20 cpu.out` |
| allocation profile | `-memprofile=mem.out -memprofilerate=1` · `go tool pprof -sample_index=alloc_space -top mem.out` and `-sample_index=alloc_objects` |
| escape analysis | `go build -gcflags='-m' ./pkg 2>&1 \| grep -e 'escapes to heap' -e 'moved to heap'` (`-m=2` explains why) |
| allocation lock | `testing.AllocsPerRun(100, func(){ … })` asserted `== N` in a test |
| GC share | `GODEBUG=gctrace=1 <binary or test>`; the per-GC line's CPU fraction |
| inlining | `go build -gcflags='-m' ./pkg 2>&1 \| grep 'can inline\|inlining call'` |
| bounds checks | `go build -gcflags='-d=ssa/check_bce/debug=1' ./pkg` |
| exported API diff | from the module root: `go run golang.org/x/exp/cmd/gorelease@latest -base=<last-tag>` compares the local tree with the tag and suggests the version bump (reported, from its docs; not run here) |
| lines changed since a commit | `git diff --numstat <BASE>..HEAD -- '*.go' ':!:*_test.go' \| awk '{s+=$1+$2} END {print s}'` against today's non-test LOC |
| Go minor at a commit | `git show <BASE>:go.mod \| grep '^go '` against `grep '^go ' go.mod` |
| struct padding | `go run golang.org/x/tools/go/analysis/passes/fieldalignment/cmd/fieldalignment@latest ./pkg` (read its report; do not run `-fix` blind) |
| mutation | no stdlib tool: hand mutants on a **copy** (A8 gives the procedure); a third-party mutator is an owner decision |
| goroutine leaks | a `TestMain` that compares `runtime.NumGoroutine()` before and after, with a short settle loop; or a goroutine profile diff |
| open descriptors | `lsof -p <pid> \| wc -l` before and after; in a test, count `/proc/self/fd` (Linux) or `/dev/fd` (macOS) |
| reproducible build | `go build -trimpath -buildvcs=true -ldflags='-s -w -X main.version=<VERSION>'` twice in two clean checkouts, compare `sha256sum` |

## Rust

| Capability | Command |
|---|---|
| format · lint | `cargo fmt --check` · `cargo clippy --all-targets -- -D warnings` |
| build · test | `cargo build --locked` · `cargo test --locked` |
| unused dependencies | `cargo +nightly udeps` (or `cargo machete`) |
| vulnerabilities · licences | `cargo audit` · `cargo deny check` |
| fuzz | `cargo +nightly fuzz run <target> -- -max_total_time=30` |
| bench | `cargo bench` (criterion), compare saved baselines `--save-baseline` / `--baseline` |
| unsafe / UB | `cargo +nightly miri test` on the crates with `unsafe` |
| allocation count | a counting `#[global_allocator]` in a test, or `dhat` (owner decision: it is a dependency) |
| API diff | `cargo semver-checks` |

## Shell, CI, containers

| Capability | Command |
|---|---|
| shell scripts | `shellcheck` on every `*.sh` and every `run:` block extracted from workflows |
| workflows | `actionlint`; every third-party action pinned to a full commit SHA; `permissions:` set least-privilege at the top |
| CI parity | the workflow runs [conventions §7](conventions.md#7-the-gate) with the same Go version as `go.mod` |
| container image | multi-stage, distroless or scratch, non-root; build from `git archive` output, never the working tree; record the digest |
| secrets in history | `git log -p --all -S '<pattern>'`; a scanner only as a supplement to reading |
