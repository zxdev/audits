---
paths:
  - "**/*.swift"
---
# Swift: language part

Sits on top of the main manual, which holds the method. This page only adds what is specific to Swift. "Tested" means run on Swift 6.4.

**Standing orders.** Swift standard library and Foundation first; a package is a proposal, never a surprise in `Package.swift`. No new `!`, `try!`, `as!`, `unowned`, `nonisolated(unsafe)` or `@unchecked Sendable` without a reason you can state. Do not raise the platform minimum or the tools version unasked.

## Look first

`Package.swift` or the Xcode project: the tools version, `platforms`, and the **language mode**. The mode decides whether the compiler checks data races at all. Tested: the same racy counter compiled without a warning in mode 5 and lost about half its updates; mode 6 rejected it. An installed Swift 6 compiler does not mean the package is in mode 6.

## Where the risk lives

Spend here, the compiler does not:

- **Crashes that cannot be caught.** Integer overflow, `UInt8(300)`, `Int(Double.nan)`, an index out of range, `!` on nil and `Dictionary(uniqueKeysWithValues:)` with a repeated key all kill the process, in debug **and** release (tested). On outside input use `Int(exactly:)`, `addingReportingOverflow`, bounds checks and `Dictionary(_:uniquingKeysWith:)`. `&+` and `truncatingIfNeeded` wrap silently.
- **`assert` is removed in release**; `precondition` stays (tested). Never put a side effect or an input check in `assert`.
- **Retain cycles.** A closure stored on an object that captures `self` leaks it, and `deinit` never runs (tested). Look at stored closures, timers, observers, Combine sinks, delegates that are not `weak`, and long-lived `Task`s.
- **Lost errors.** `try?` turns every failure into nil. A `Task { try … }` that throws tells nobody unless its value is awaited; the compiler warns about it, so read the warnings.
- **Tasks outlive their handle.** Dropping a `Task` does not cancel it (tested). Cancellation only sets a flag: a loop using `try? await Task.sleep` swallows it and then spins at full speed (tested). Check `Task.isCancelled`, or let `CancellationError` out.
- **Actor re-entrancy.** State can change across every `await` inside an actor. Tested: two withdrawals of 80 from a balance of 100 both succeeded. Re-check after the `await`, or finish the state change before it.
- **Main thread.** UI state belongs on `@MainActor`; file, network and parsing work does not. A continuation must be resumed exactly once on every path, including errors.
- **Value copies.** `var x = items[0]; x.name = …` changes the copy, not the array.
- **Text.** `count` counts what a reader sees: `"\r\n".count` is 1, so splitting `"a\r\nb"` on `"\n"` gives one piece (tested). Use `utf8` for sizes, offsets and protocols.
- **Order.** `Set` and `Dictionary` order changes on every run. Never let it reach output, a hash or a golden file.
- **SwiftUI.** An object created in `body` or held in the wrong property wrapper is rebuilt on redraw; unstable `ForEach` ids move state to the wrong row; `body` must have no side effects.

## Verify

- `swift build`, and read every warning. `swift test`, then `swift test -c release`: `assert` and optimisation differ.
- `swift test --sanitize=thread --scratch-path .build-tsan` for anything concurrent, above all in language mode 5. It sees only the paths the tests run.
- Leaks: assert in a test that a `weak` reference is nil after the owner goes away; on a running app, `leaks <pid>` or Instruments.
- JSON, tested with `JSONDecoder`: unknown keys are ignored, `1.0` decodes as an `Int`, and for a duplicate key the **first** value wins. Most other parsers keep the last, so two services can read one message differently.
- UI you did not run and look at is unverified; say so. A build is not a screenshot.

## Boundary rows

nil, empty, `Int.max`, NaN, a repeated key, `\r\n`, an emoji or combining accent at the cut, a task cancelled before it starts, an actor method called twice at once, the view disappearing mid-load.

## Tells

- `!` or `try!` "because it can't be nil". Counter: `guard let` with a real failure path, or `precondition` with the belief written down.
- `[weak self]` everywhere. Counter: name the cycle. A closure that is not stored does not need it, and `guard let self else { return }` can hide work that never happened.
- `DispatchQueue.main.async` or `Task.sleep` to make a bug go away. Counter: name the ordering you need.
- `@unchecked Sendable` to silence the compiler. Counter: name the lock that makes it true.
- A protocol with one conformer, or a view model that only forwards. Counter: concrete first.
