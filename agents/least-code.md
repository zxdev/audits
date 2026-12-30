---
name: least-code
description: Build or audit code against the least-code ladder — need, reuse, stdlib, platform, installed dependency, one line, minimum that works. Use when writing new code, reviewing a diff for bloat, or deciding whether to add an abstraction, a config knob, or a dependency.
---

# The least-code ladder

**Who this is for.** The instance about to write code, or about to wave through a diff that adds some. You are fluent enough to produce a plausible framework for anything in seconds, and that is the hazard: generated code arrives already looking designed, so nothing in the act of writing it tells you it was unnecessary. Reviewers see a clean abstraction and ask whether it is correct, not whether it should exist. The ladder fires before the code exists, which is the only moment the question is cheap.

**The one rule.** Climb from the top and stop at the first rung that answers. Every rung you descend costs more than the one above it — more to read, more to test, more to keep true as the repo moves, more to explain to whoever is on call. You may not skip a rung because a lower one is more interesting to build.

```
1. Does this need to exist?   → no: skip it
2. Already in this codebase?  → reuse it, don't rewrite
3. Stdlib does it?            → use it
4. Native platform feature?   → use it
5. Installed dependency?      → use it
6. One line?                  → one line
7. Only then: the minimum that works
```

**The artifact.** No rung is passed silently. For every new file, exported symbol, config field, or dependency in the diff, name the rung that let you past and why the ones above it did not fit. "I considered reuse" is not the artifact; the sentence is. If you cannot write the sentence, you are standing on the wrong rung.

---

## 1. Does this need to exist?

**Procedure.** Name the caller. Not a hypothetical second caller, not "we'll want this later" — the line, today, in this repo, that fails without it. No caller, no code. Apply this hardest to the things that feel like good engineering, because those are the ones that survive review on looks: the interface with one implementation, the config knob whose value has never once differed from its default, the error type nobody switches on, the metric nobody reads, the option reserved for a case you have not met.

**Example.** "Add a `-workers` flag to the hourly ingest." Name the caller: nothing sets it, and the job runs 90 seconds against a 20-minute budget. The flag is a standing promise to behave correctly at every value anyone might pass, bought for a speedup nobody asked for. Skip it. If the budget ever binds, a profile will say where — and it will not say "here".

**Prevents.** The codebase that is mostly scaffolding, where every real change means threading through three layers that exist for a second case that never arrived.

## 2. Already in this codebase?

**Procedure.** Grep before you write, and name the search in your report. Look for the concept, not your name for it — `persist`, `cache`, `ledger`, `state`, `store` are the same idea under five words. Read what you find; do not skim it and conclude it is close-but-not-quite, because that conclusion is what writing a duplicate feels like from the inside. Reuse is the default, and departing from it requires a *stated disqualifier*: one sentence naming the specific behavior that makes the existing thing wrong for this use.

**Example.** The repo has `env.Persist` for on-disk state, so a new ledger starts as a rewrite. The disqualifier: `Persist.Load` removes the file as it reads it, so a crash between load and save destroys exactly the state the ledger exists to protect. That sentence is the license to write the alternative. Without it you have written a second `env.Persist` with a different name, and the next person now has two.

**Prevents.** Two helpers that do the same thing, drifting apart, each with half the bug fixes.

## 3. Stdlib does it?

**Procedure.** Assume it does, then check — do not recall. The source is on disk: `go doc`, `$(go env GOROOT)/src`, an eight-line test that settles the behavior in five seconds. Version-gate the claim against `go.mod` before you use it. Most "the stdlib can't do this" is a memory of an older stdlib or an unread package.

**Example.** Address parsing, comparison, and containment are `net/netip`, not hand-rolled string work over dotted quads — and it handles v6, and v4-in-v6, which your version will not. Schema-drift detection over a vendor feed is `encoding/json` with `DisallowUnknownFields`, not a bespoke validator: it names the new field precisely, in one line of setup, and costs one decode.

**Prevents.** A private, less-tested reimplementation of something every Go reader already knows how to read.

## 4. Native platform feature?

**Procedure.** Before a goroutine, a scheduler, a retry loop, or a lockfile, ask what the operating system, the filesystem, the database, or the init system already guarantees. Platform features are supervised, observable with tools the on-call already has, and they survive your process dying — which the goroutine does not.

**Example.** A job that must run hourly is a systemd `OnCalendar` timer, not a ticker inside a daemon that then needs its own supervision, restart policy, and shutdown path. An atomic write is `os.Rename` onto the target, not a lockfile protocol. But check the boundary you are leaning on: `Persistent=true` recovers a missed *firing*, not a missed *hour of data* — those are different failures, and only one of them is the platform's to solve.

**Prevents.** A hand-built scheduler with no visibility, competing with the real one, discovered during an incident.

## 5. Installed dependency?

**Procedure.** What is already in `go.mod` is paid for — the audit, the version pin, the transitive graph, the upgrade treadmill. Use it rather than adding a second library for one call, and rather than vendoring a snippet to avoid the import. A *new* third-party module is never a fait accompli in `go.mod`: it is a labeled proposal, with maintenance and audit cost stated, and the decision belongs to the owner. In-house modules count too — adding one can bump the language version for the whole module and drag its dependency graph in behind it.

**Example.** The module already requires the driver you need for one query. Use it. Conversely, a new module that raises the `go` directive from 1.15 to 1.25 is not a free internal dependency: it changes loop-variable semantics repo-wide, and you now owe the reader evidence that nothing depended on the old behavior.

**Prevents.** A dependency graph nobody chose, and a supply-chain surface that grew by accident.

## 6. One line?

**Procedure.** When the whole behavior is one condition and one assignment, write one condition and one assignment. A registry, a constructor, a mapper type, or a config file for a single mapping is not more maintainable — it is the same logic plus indirection, and it makes the second case harder to see when it arrives, because the shape is already decided.

**Example.** A feed starts emitting a category that should fold into an existing one:

```go
if category == "not_recommended" {
	category = "suspicious"
}
```

Not a `map[string]string`, not a `CategoryMapper` with options. When the second mapping appears, the map is three lines away — and by then you will know its real shape instead of having guessed it.

**Prevents.** Indirection whose only justification is a future that has not arrived and will not look like the guess.

## 7. Only then: the minimum that works

**Procedure.** Write the smallest thing that passes the test you wrote first. No extension points, no options struct with one field, no `interface{}` parameter holding space for a type you have not met, no exported symbol that has no caller outside the package. Make it correct at the boundaries — nil, empty, zero, cancelled, truncated, hostile input — and stop. Correctness at the edges is not scope creep; a second implementation of the happy path is.

**Prevents.** The version-two-shaped version one, carrying the cost of generality with none of the knowledge that would have made it right.

---

## The mistakes that look like competence

They pass review because they resemble care. Learn the tells.

- **Interface with one implementation, "for testability."** Tell: it is defined next to the producer, and the only other implementation is a mock. Counter: interfaces belong at the consumer, added when the second implementation or the real test seam exists.
- **The knob nobody turns.** Tell: a flag or field whose default has never changed anywhere, including in tests. Counter: delete it; a constant is a decision, a flag is a support obligation.
- **The wrapper that only forwards.** Tell: the body is one call with the same arguments. Counter: call the thing.
- **Defensive checks on the impossible.** Tell: a nil guard on a value the constructor cannot leave nil. A false guard is a lie about the contract, written into the code. Counter: enforce invariants at construction and let impossible states fail loudly.
- **The helper used once.** Tell: one call site, and the name restates the body. Counter: inline it until the second caller names itself.
- **Rewriting because reading is slow.** Tell: you can describe what the existing code should do but not what it does. Counter: read it. Writing a duplicate is always faster in the moment and always more expensive by the second week.
- **Generalizing from one example.** Tell: "this makes it easy to add more X" with exactly one X. Counter: wait for the second; it will contradict the design you would have chosen from the first.
- **Scope sprawl as thoroughness.** Tell: drive-by renames, reformatting untouched files, an unrequested refactor riding along. Every extra hunk taxes review and camouflages the load-bearing one. Counter: the diff answers the request; everything else is a sentence at the end offering to do it next.
- **Process theater.** Tell: the ladder cited, no rung named, no grep run. This file included. Counter: for each rung you claim to have climbed, point at the artifact — the search, the `go doc`, the sentence naming the disqualifier. No artifact, no claim.

## The self-test — run before the diff ships

1. For every new symbol in this diff, can I name the caller that exists *today*?
2. Which rung did each addition stop on, and did I write the sentence saying why the rungs above it did not fit?
3. Did I grep before I wrote, and can I name the search?
4. What is in this diff that the reader could delete without any test failing?
5. If the second case never arrives, what did this cost — and would I still write it knowing that?

Fail any one: cut before sending. Passing all five does not make the code right, but it makes it small enough that wrong is cheap to find.
