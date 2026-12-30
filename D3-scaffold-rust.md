# Prompt — scaffold a Rust repo (house skeleton)

Bring the repository in the **current working directory** into conformance with the Rust skeleton below. This is
[D3](D3-scaffold.md) for Rust: it states only what differs. Read D3 as well, and follow these sections of it as
written:

- [License](D3-scaffold.md#license)
- [Documentation layer](D3-scaffold.md#documentation-layer-the-required-set-headings-now-content-in-the-phase-that-builds-it)
  (the page set; read "each root `.go` file" as "each module and crate")
- [The gate, CI and the merge rule](D3-scaffold.md#the-gate-ci-and-the-merge-rule), for CI, the PR check, CODEOWNERS and
  labels; the gate script itself is below
- [Output](D3-scaffold.md#output)

The same rules hold: create what is missing, **never overwrite existing content**, invent no behaviour. If the repo
already has a `Cargo.toml`, report how it differs from this page and change nothing in it without asking.

Substitute throughout: `<name>`, the base name of the repo's directory (derive it, don't ask); `<ORG>`
([conventions §1](conventions.md#1-placeholders)); `<one line>`, from the approved scope; `<version>`, the current stable
Rust, from `rustc --version`.

## Repo identity

- The package is `<name>`. In code, Cargo turns hyphens into underscores: `my-tool` is imported as `my_tool`.
- **One package with a library and a thin binary.** `src/lib.rs` is the product; `src/main.rs` parses arguments and calls it.
  Leave `main.rs` out if the scope has no program.
- **Not a workspace yet.** Split into `crates/<sub>/` when a second crate has a reason to exist: a proc macro, a
  separate release, or a dependency most users should not carry.
- `Cargo.lock` is committed, for libraries as well.

## Layout

```
<name>/
├── Cargo.toml               # below
├── Cargo.lock               # committed
├── rust-toolchain.toml      # pins the toolchain, so a gate never fails with no change in the repo
├── clippy.toml              # below
├── src/
│   ├── lib.rs               # the library: crate docs, then one concern per module
│   ├── main.rs              # the program: thin
│   └── bin/<tool>.rs        # accessory tools, one file each, only when one exists
├── tests/                   # integration tests: public API only
├── benches/                 # only when a benchmark exists
├── examples/<topic>.rs      # runnable programs, one per way to use the library
├── examples/README.md       # table of examples + the command that runs each
├── fuzz/                    # made by `cargo fuzz init` in the phase that builds a parser, not now
├── hack/gate.sh             # the commit gate, below
├── .github/                 # as D3
├── .claude/CLAUDE.md        # copy of manuals/claude-code-reasoning-rust.md; local, gitignored
├── .gitignore               # below
├── README.md                # as D3
└── docs/                    # as D3
```

Create a directory when it has something in it. An empty `benches/` or `src/bin/` is noise. Unit tests go in a
`#[cfg(test)] mod tests` beside the code they test.

A repo that is deployed as a service also gets D3's tracked `build/<name>` script, building with
`cargo build --release --locked --target x86_64-unknown-linux-musl`. Leave it out otherwise.

## Files

`Cargo.toml`:

```toml
[package]
name = "<name>"
version = "0.1.0"
edition = "2024"
rust-version = "<version>"
description = "<one line>"
repository = "https://github.com/<ORG>/<name>"
publish = false

[dependencies]

[lints.rust]
unsafe_code = "forbid"
missing_docs = "warn"

[lints.clippy]
cast_possible_truncation = "warn"
cast_sign_loss = "warn"
let_underscore_must_use = "warn"
unwrap_used = "warn"

[profile.release]
overflow-checks = true
```

What the choices mean, so that changing one is a decision:

- **`unsafe_code = "forbid"`** cannot be switched off further down. A repo that needs `unsafe` changes it to `deny`, allows it
  on one small module, and runs Miri (the gate does so once it finds any).
- **The clippy lints** are the silent traps from the [Rust manual](manuals/claude-code-reasoning-rust.md) that default clippy
  does not report. The gate turns warnings into errors.
- **`overflow-checks = true`** makes release builds panic on overflow, as debug builds do, instead of wrapping. Turn it off only
  with a benchmark that shows the cost.
- **`publish = false`** prevents an accidental upload to crates.io. Remove it at release, by [L4](L4-release.md).

`rust-toolchain.toml`:

```toml
[toolchain]
channel = "<version>"
components = ["rustfmt", "clippy"]
```

With rustup, the first `cargo` command in the repo downloads this exact version if it is not installed, even when `stable`
is the same release. Tell the owner before that happens.

`clippy.toml`:

```toml
allow-unwrap-in-tests = true
```

`src/lib.rs`, until the first build phase:

```rust
//! <one line>
```

`src/main.rs`, until the first build phase:

```rust
//! <one line>

fn main() {
    println!("{} {}", env!("CARGO_PKG_NAME"), env!("CARGO_PKG_VERSION"));
}
```

`.gitignore`:

```gitignore
target/

# Editor/IDE
.vscode/
.claude

# macOS
.DS_Store

# working plans stay local; the rest of docs/ is committed
docs/plan/
```

`hack/gate.sh`, executable. It runs the Rust list of [conventions §7](conventions.md#7-the-gate), and a tool that is missing
is a failure, never a skip:

```sh
#!/usr/bin/env bash
# The commit gate. Everything must pass; a missing tool is a failure.
set -euo pipefail
cd "$(dirname "$0")/.."

step() { printf '\n== %s\n' "$*"; "$@"; }

step cargo fmt --all --check
step cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
step cargo check --workspace --locked --no-default-features
step cargo test --workspace --locked
step cargo test --workspace --locked --release
RUSTDOCFLAGS='-D warnings' step cargo doc --workspace --locked --no-deps

# Miri needs nightly, so it runs only when there is unsafe code to check.
if git grep -qwE 'unsafe (\{|fn|impl|trait|extern)' -- '*.rs'; then
  step cargo +nightly miri test --workspace --locked
fi

printf '\ngate: ok\n'
```

If the declared `rust-version` is ever older than the pinned toolchain, add
`step cargo +<rust-version> check --workspace --locked`.

## Standing conventions

- std before any crate. Propose a crate as a labelled option first, with its transitive crates, build scripts and proc
  macros (`cargo tree -e normal,build`).
- No attribution lines or tags in code, commits or docs.
- Versions start at `0.1.0`. In Cargo a change of the second number (`0.1` to `0.2`) is a breaking one, so bump it for
  every breaking change. Git tags are `v0.1.0`. Rust has no import-path penalty at 1.0, so moving there is an owner decision and
  not something to avoid.
- Workflow as in D3: the scaffold commits on `main`; after that every change is a branch and a PR that closes an issue.

## Check before you finish

1. `cargo generate-lockfile`, then `git add` the new files: the gate looks for `unsafe` in tracked files only.
2. Run `hack/gate.sh`. It must end with `gate: ok` on the empty skeleton.
3. Show that it can fail: add `pub fn f() {}` with no doc comment to `src/lib.rs`, run it, see it go red, and take the line out.
4. Report the output of both, then follow D3's [Output](D3-scaffold.md#output) section.
