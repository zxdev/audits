---
paths:
  - "**/*.rs"
  - "**/Cargo.toml"
---
# Rust: language part

Sits on top of another main manual, in a repo where Rust is not the main language. A mainly-Rust repo uses the full Rust manual (`claude-code-reasoning-rust.md`) instead; never load both. "Tested" means run on Rust 1.100.

**Standing orders.** std first; a crate is a proposal, with its transitive crates, build scripts and proc macros stated. No new `unsafe`, crate-level `#[allow]` or higher `rust-version` without asking. It compiling proves memory safety in safe code, and nothing about the logic.

## Look first

`Cargo.toml`: `edition`, `rust-version`, features, `[profile.release]`. The edition changes when values are dropped, so the same line can deadlock in one crate and not in another. Code behind a feature you did not enable was not even type-checked.

## Where the risk lives

Safe Rust already rules out data races and use-after-free. Spend here instead:

- **Debug and release differ.** By default overflow panics in debug and wraps in release: `0usize - 1` becomes a huge number (tested). `debug_assert!` is gone in release.
- **`as` never fails.** `300i32 as u8` is 44, `-1i32 as usize` is `usize::MAX`, `NaN as i32` is 0 (tested). Use `try_from` on outside input.
- **Panics from input.** `unwrap`, indexing, slicing a `str` inside a character, `Duration` subtraction, `Vec::with_capacity(n)` with an untrusted `n`. Deep recursion aborts the process and `catch_unwind` does not catch it (tested).
- **Lock lifetime.** `match m.lock().unwrap().next()` holds the lock through every arm (tested), so taking it again inside deadlocks. Bind the value with `let` first. `let _ = guard` unlocks at once; `let _guard = …` holds.
- **Lost errors.** `let _ = fallible()`, `.ok()`, and a `BufWriter` dropped without `flush()`, which discards the write error (tested).
- **Threads and tasks.** A panic in a spawned thread is lost unless someone checks `join`. `Rc` and `Arc` cycles leak and never run `Drop` (tested).
- **Async.** A future can be dropped at any `.await`, leaving half-done work. Do not hold a std lock across an `.await` or block the executor.
- **`unsafe` and FFI.** Every guarantee is off, and at a language boundary (C, Swift, Python, Go) nobody checks ownership, lifetimes or panics crossing over. Name who frees each pointer.
- **Order.** `HashMap` order changes between instances; never let it reach output, a hash or a golden file.

## Verify

- `cargo fmt --all --check`; `cargo clippy --workspace --all-targets --all-features --locked -- -D warnings`. Default clippy says nothing about truncating casts or `let _ =` on a `Result` (tested); to audit, add `-W clippy::cast_possible_truncation -W clippy::let_underscore_must_use`.
- `cargo test --workspace --locked`, **and again with `--release`**.
- `cargo +nightly miri test` on crates with `unsafe`. It sees only the paths the tests run, and cannot run most FFI.
- Behaviour claims: write the ten-line test, or read the crate's source in `~/.cargo/registry/src` at the version in `Cargo.lock`.
- Performance: release builds only, repeated, with `std::hint::black_box`.

## Boundary rows

empty slice, `None`, 0, `MAX`, `MAX` + 1 before a cast, invalid UTF-8, a multi-byte character at the cut, a duplicate JSON key (a serde struct rejects it, a `Value` keeps the last), a poisoned lock, a future dropped at each `.await`.

## Tells

- `.clone()` or `Rc<RefCell<_>>` added until the borrow checker stops. Counter: say who owns the data.
- `// SAFETY: this is safe`. Counter: name the invariant and who upholds it.
- `unwrap()` on input in a library. Counter: bad input is a `Result`.
- A trait with one implementation, or a macro for three lines. Counter: concrete first.
- "If it compiles, it works." Counter: show the test output, in the profile that ships.
