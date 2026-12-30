# Toolchains — the command for each capability

A pass names a capability ("run the fuzz targets", "profile allocations"); this page gives the command, for
[Go](#go), [Rust](#rust), [Swift](#swift), [Python](#python) and [TypeScript](#typescript); the [shell, CI and container](#shell-ci-containers) rows apply to every repo. The gate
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

Run from the workspace root, with `--locked` so the committed `Cargo.lock` is what gets checked. `cargo clippy`
and `cargo fmt` come with rustup. Miri, sanitizers, `cargo fuzz` and `-Z` flags need the nightly toolchain
(`rustup +nightly component add miri rust-src`); the repo itself stays on stable. Rows marked † need a separately
installed tool and were not run here (*reported*, from each tool's docs).

| Capability | Command |
|---|---|
| list non-test source with LOC (A0 shards) | `git ls-files '*.rs' ':(exclude,glob)**/tests/**' ':(exclude,glob)**/benches/**' \| xargs wc -l`; unit tests inside `src/` files are counted, so subtract `#[cfg(test)]` modules |
| crates in the workspace | `cargo metadata --locked --no-deps --format-version 1 \| jq -r '.packages[].name'` |
| dependency graph, direct vs indirect | `cargo tree --locked -e normal --depth 1` (direct) · `cargo tree --locked -e normal` (all) · `cargo tree --locked -d` (duplicate versions) |
| why a crate or feature is on | `cargo tree --locked -e features -i <crate>` |
| zero-dep assertion | `cargo tree --locked -e normal,build --prefix none` prints only the workspace's own crates |
| code that runs at build time | `cargo tree --locked -e build`, then read each `build.rs` and proc macro |
| lint and format | `cargo fmt --all --check` · `cargo clippy --workspace --all-targets --all-features --locked -- -D warnings` |
| audit lints (off by default) | `cargo clippy --locked -- -W clippy::cast_possible_truncation -W clippy::let_underscore_must_use` |
| build · test | `cargo build --locked` · `cargo test --workspace --locked`, then again with `--release`: overflow panics in debug and wraps in release |
| one test, with output | `cargo test --locked <name> -- --nocapture` · list them: `cargo test --locked -- --list` |
| dead code | the compiler's `dead_code` lint covers private items; for `pub` items not reachable outside the crate: `cargo rustc --locked --lib -- -W unreachable_pub` |
| unused dependencies | recent cargo warns `unused dependency` in `cargo check` (seen on 1.100); on older versions `cargo machete` † or `cargo +nightly udeps` † |
| vulnerabilities | `cargo audit` †; it matches versions and does not show whether the code is reachable, so trace that by hand |
| licences | `cargo tree --locked -e normal --prefix none -f '{p} {l}' \| sort -u`; policy check: `cargo deny check` † |
| unsafe / undefined behaviour | `cargo +nightly miri test --locked`; sees only the paths the tests run, and cannot run most FFI |
| data races (only `unsafe` or FFI can cause them) | `RUSTFLAGS=-Zsanitizer=thread cargo +nightly test --lib -Zbuild-std --target <host-triple>`; `--lib`, because the doc-test step fails under it |
| find `unsafe` | `git grep -nw unsafe -- '*.rs'` |
| panics reachable from input | `cargo clippy --locked -- -W clippy::unwrap_used -W clippy::expect_used -W clippy::indexing_slicing`; then fuzz the parsers |
| coverage | `cargo llvm-cov --locked --summary-only` |
| fuzz | `cargo +nightly fuzz list` · `cargo +nightly fuzz run <target> -- -max_total_time=30` |
| bench | `cargo bench`; with criterion, compare with `-- --save-baseline <name>` and `-- --baseline <name>` |
| allocation count | a counting `#[global_allocator]` in a test, or `dhat` (owner decision: it is a dependency) |
| type size and padding | `cargo +nightly rustc --locked --lib -- -Zprint-type-sizes` |
| generated code (bounds checks, inlining) | `cargo rustc --locked --release --lib -- --emit asm`, then read the `.s` file under `target/release` |
| exported API diff | `cargo semver-checks` † |
| minimum Rust version | `cargo +<rust-version> check --workspace --locked` |
| lines changed since a commit | `git diff --numstat <BASE>..HEAD -- '*.rs' \| awk '{s+=$1+$2} END {print s}'` |
| Rust version at a commit | `git show <BASE>:Cargo.toml \| grep -E '^(edition\|rust-version)'` |
| mutation | hand mutants on a **copy** (A8 gives the procedure); `cargo mutants` † is an owner decision |
| what a published crate contains | `cargo package --list` |
| reproducible build | `cargo build --release --locked` in two clean checkouts, compare `shasum -a 256`; add `RUSTFLAGS="--remap-path-prefix=$PWD=/src --remap-path-prefix=$HOME/.cargo=/cargo --remap-path-prefix=$(rustc --print sysroot)=/rust"` to keep local paths out of the binary |

## Swift

Everything here ships with Xcode. For an Xcode project, replace `swift build` and `swift test` with
`xcodebuild build` and `xcodebuild test`, plus `-scheme` and `-destination` (not run here).

| Capability | Command |
|---|---|
| list non-test source with LOC (A0 shards) | `git ls-files '*.swift' ':(exclude,glob)**/Tests/**' ':(exclude,glob)**/Package.swift' \| xargs wc -l` |
| targets, tools version | `swift package describe` |
| dependency graph | `swift package show-dependencies`; read `Package.resolved` for the pinned versions, which can include packages that are never linked |
| zero-dep assertion | `swift package show-dependencies --format json \| jq '.dependencies \| length'` prints 0 |
| packages linked directly | `swift package describe --type json \| jq -r '.targets[] \| select(.type != "test") \| .product_dependencies[]?' \| sort -u` |
| code that runs at build time, and binaries | after a build: `grep -nE '\.(plugin\|macro\|binaryTarget)\(' Package.swift .build/checkouts/*/Package.swift`, then read each one |
| licences | after a build, read `.build/checkouts/*/LICENSE*` for each linked package; also search its source for adapted code with its own notice |
| build from the pinned versions | `swift build --force-resolved-versions` |
| format · warnings as errors | `swift format lint --strict -r Sources Tests` · `swift build -Xswiftc -warnings-as-errors` |
| test · list · one test | `swift test` · `swift test list` · `swift test --filter <name>` |
| release-mode test | `swift test -c release --scratch-path .build/rel` (inside `.build`, so the usual ignore rule covers it) |
| data races | `swift test --sanitize=thread --scratch-path .build/tsan`; at compile time, `-Xswiftc -strict-concurrency=complete` warns in language mode 5 |
| coverage | `swift test --enable-code-coverage`, then `swift test --show-codecov-path` for the JSON |
| leaks | `leaks <pid>` on a running app; in a test, a `weak` reference that must be nil afterwards |
| isolated home | `d=$(mktemp -d); CFFIXED_USER_HOME=$d HOME=$d <program or swift test>`. `HOME` alone moves only `getenv("HOME")`; `CFFIXED_USER_HOME` moves `NSHomeDirectory`, `~`, `FileManager` and Application Support. **Neither moves `UserDefaults`**, which still writes the real `~/Library/Preferences`: use a separate suite. With `HOME` moved no default keychain is found, so do not rely on Keychain code there |
| opt-in test tier (L1, L3) | `@Suite(.enabled(if: ProcessInfo.processInfo.environment["<PROJECT>_LIVE"] == "1", "set <PROJECT>_LIVE=1"))`; Swift Testing reports the rest as skipped |
| unused code | the compiler does not report it. Leads, one name per line: `git grep -hoE '(func\|var\|let\|class\|struct\|enum) +[A-Za-z_][A-Za-z0-9_]*' -- 'Sources/*.swift' \| awk '{print $2}' \| sort -u`, then keep each name that `git grep -how <name> -- '*.swift'` finds once. It misses unused overloads and names reused elsewhere; `periphery scan` is a third-party tool (reported, not run here) |
| fuzz | Xcode's Swift rejects `-sanitize=fuzzer`; use a table test over malformed, truncated and random inputs with a fixed seed |
| mutation | hand mutants on a **copy**, with the loop below |
| exported API diff | `swift package diagnose-api-breaking-changes <last-tag>` |
| vulnerabilities | no standard tool: check each dependency's advisories by hand |
| lines changed since a commit | `git diff --numstat <BASE>..HEAD -- '*.swift' \| awk '{s+=$1+$2} END {print s}'` |
| tools version at a commit | `git show <BASE>:Package.swift \| head -1` |

The A8 loop for Swift. It builds first, so a mutant that does not compile is not counted as killed. The `pkill`
is needed because a timeout stops `swift test` but not the helper process that runs the tests; the pattern
matches only processes started from this copy. `<seconds>` is three times the normal test time.

```sh
for p in mutants/M*.patch; do
  git apply "$p" || { echo "$p does-not-apply"; continue; }
  if ! swift build --build-tests >/dev/null 2>&1; then r=does-not-build
  elif perl -e 'alarm shift; exec @ARGV' <seconds> swift test --skip-build --filter <Tests> >/dev/null 2>&1; then r=survived
  else r=killed; pkill -f "$(pwd -P)/.build/"; fi
  echo "$(basename "$p" .patch) $r" >> results.txt
  git checkout -- .
done
```

## Python

Run inside the repo's own environment; never install into the system Python or another project's virtualenv.
With `uv`, prefix commands with `uv run`. `ruff`, `mypy`, `pyright`, `pytest`, `coverage`, `pip-audit` and
`vulture` are packages; one the repo does not already use goes in a throwaway environment, not in its requirements.

| Capability | Command |
|---|---|
| list non-test source with LOC (A0 shards) | `git ls-files '*.py' ':(exclude,glob)**/tests/**' ':(exclude,glob)**/test_*.py' \| xargs wc -l` |
| lint · format | `ruff check .` · `ruff format --check .` |
| audit lints | `ruff check --select B,BLE,S,ASYNC,DTZ,RUF006,PLW1510 .` |
| types | `mypy .` or `pyright`; `mypy --strict` also reports the functions whose bodies it skipped |
| test, with leaks and lost coroutines failing | `python -X dev -m pytest -W error` |
| list tests · one test | `python -m pytest --collect-only -q` · `python -m pytest -k <name>` |
| coverage | `coverage run -m pytest` · `coverage report` |
| unused code | `vulture .` (a list of leads: it cannot see dynamic use) |
| every file parses | `python -m compileall -q .` (does not run or import anything) |
| installed packages, conflicts | `python -m pip list` · `python -m pip check` |
| vulnerabilities | `pip-audit -r requirements.txt`, or `pip-audit` for the active environment |
| CPU profile | `python -m cProfile -s cumtime <script.py>` |
| microbenchmark | `python -m timeit -s '<setup>' '<statement>'` |
| lines changed since a commit | `git diff --numstat <BASE>..HEAD -- '*.py' \| awk '{s+=$1+$2} END {print s}'` |

## TypeScript

Shown for `npm`; use the package manager whose lock file is in the repo. Add `--ignore-scripts` when installing
code you have not read.

| Capability | Command |
|---|---|
| list non-test source with LOC (A0 shards) | `git ls-files '*.ts' '*.tsx' ':(exclude,glob)**/*.test.*' ':(exclude,glob)**/*.spec.*' \| xargs wc -l` |
| install exactly what is locked | `npm ci` |
| types | `npx tsc --noEmit`; stricter for an audit: add `--noUncheckedIndexedAccess --exactOptionalPropertyTypes` |
| lint | `npx eslint . --max-warnings 0`; for an audit, typescript-eslint's `recommendedTypeChecked` config, which finds floating promises |
| format | `npx prettier --check .` |
| test | `npm test`, or `npx vitest run`; vitest does not check types |
| dependency graph, shipped only | `npm ls --omit=dev --all`; direct only: `npm ls --omit=dev --depth 0` |
| packages that run code on install | `npm query ':attr(scripts,[postinstall])'` |
| vulnerabilities | `npm audit --omit=dev`; matches versions, does not show whether the code is reachable |
| what a published package contains | `npm pack --dry-run` |
| CPU profile (Node) | `node --cpu-prof <file.js>`, then open the `.cpuprofile` in browser dev tools |
| lines changed since a commit | `git diff --numstat <BASE>..HEAD -- '*.ts' '*.tsx' \| awk '{s+=$1+$2} END {print s}'` |

## Shell, CI, containers

| Capability | Command |
|---|---|
| isolated home | `HOME=$(mktemp -d) <program>` moves the home that Go, Rust, Python and shell programs see (Node too, not run here); a Mac app needs [Swift's row](#swift) as well |
| list scripts with LOC (A0 shards) | `git ls-files '*.sh' \| xargs wc -l`; scripts that delete, install or sign belong in a shard like any other code |
| shell scripts | `shellcheck` on every `*.sh` and every `run:` block extracted from workflows |
| workflows | `actionlint`; every third-party action pinned to a full commit SHA; `permissions:` set least-privilege at the top |
| CI parity | the workflow runs [conventions §7](conventions.md#7-the-gate) with the same Go version as `go.mod` |
| container image | multi-stage, distroless or scratch, non-root; build from `git archive` output, never the working tree; record the digest |
| secrets in history | `git log -p --all -S '<pattern>'`; a scanner only as a supplement to reading |
