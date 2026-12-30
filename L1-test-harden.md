# L1 — Test, fuzz and harden

Bring `<REPO>` to a state where every unit and every path that matters is **tested, fuzzed and adversarially
hardened**, deterministically, in the default `go test ./...`. Hunt for defects while doing it; when one is
found, **fix the root cause in production code and add the regression test**. This is the hermetic CI gate;
[L3](L3-live-integration.md) and [L3b](L3b-cluster-topology.md) are the live tiers whose finds are distilled
back into it.

(Was L2 in the old set. It absorbs the old L1's "run the existing suite" and hardening checklists. It does
not re-check docs, dead code or duplication: [A1](A1-torture-chamber.md) owns those and its run record is an
input.)

**Inputs**: the A0 plan; the A1, A3, A5, A6 run records (their `type:test` issues and "needs a test" items are
the first work); the build prompt's guarantees table. Budget: the "any other pass" row of
[conventions §2](conventions.md#2-tiers-budgets-and-stop-rules), with the L1 work itself bounded by the
coverage ledger's gaps: a repo whose build left a complete suite gets a ledger and little else.

## Rules

1. **Stdlib in the default test tree** (`testing`, `testing/fuzz`, `testing/quick`, `net/http/httptest`,
   `testing/fstest`, `testing/synctest` where the Go version has it). Modules of your own org are fine. A
   third-party **reference implementation**, when authorised, lives only in a nested module with its own
   `go.mod` (`bench/compat/`, `_ref/<x>/`), excluded from `go test ./...`, for differential tests and A/B
   benchmarks.
2. **Never weaken production code to make a test pass.** A test that passes only with a looser bound or a
   skipped check has found a bug or is wrong.
3. **Deterministic, network-free, `-race`-clean.** No wall-clock reads, no ordering luck. Anything live or
   long goes behind `//go:build integration` or a `testing.Short()` skip with a one-line reason (Swift: the
   *opt-in test tier* row in [toolchains](toolchains.md#swift)).
4. **Every test asserts real behaviour.** No snapshot of current output without the reason it is right.
   Table-driven with named cases.
5. **Extend existing harnesses before building new ones.**

## 0. Baseline and the coverage ledger

Run the existing suite and record it: `go test -race -count=1 ./...` (tests, failures, races), per-package
coverage, `go test -list '^Fuzz'` and the targets run within the 10-minute pass fuzz budget, the integration tier compiled under its tag, the
benchmarks listed. Commands in [toolchains](toolchains.md#go).

Then the **coverage ledger**, sized to stay useful:

- **per guarantee** (the build prompt's table, A5's ledger): the test that falsifies it, or the gap;
- **per package**: coverage %, harness, fuzz targets, benchmarks;
- **per uncovered or partly covered exported symbol and error path** (from the cover profile), the exact
  blocker and the exact artifact needed ("dials a hard-coded address: needs an injectable endpoint"). Covered
  symbols are not listed one by one.

## 1. Harnesses

Build or extend, stdlib-only and deterministic, whichever the ledger needs: a **fake peer or server** on
loopback (happy path plus malformed, truncated, oversized, slow, duplicate, out-of-order and spoofed
responses); a **fixture generator** for structured or signed inputs (every valid shape, every invalid
variant); an **injected clock** for anything with TTLs, timeouts, retries or cadence; **loopback TLS** with an
in-memory certificate; a **crash-simulating filesystem seam** for durability code (an unsynced write can be
lost or torn; a rename is lost until the directory is synced); temp-dir sinks with drain-on-close checks.

## 2. Tests

Per package, table-driven: happy path, every documented error, every boundary, every retry and fallback.
Apply the **failure-variant matrix** ([B1 §5](B1-build-prompt-template.md#5-test-clauses-and-the-failure-variant-matrix))
to every public entry point and CLI flag, and the **concurrency and lifecycle matrix**
([B1 §6](B1-build-prompt-template.md#6-concurrency-and-lifecycle-matrix)) to every type that is shared or owns
a resource. `cmd/`: flag wiring (every flag read and tested, including malformed numbers), mode selection,
graceful shutdown, exit codes.

## 3. Fuzz

A `testing/fuzz` target for **every byte-parsing and trust-boundary surface**, each asserting: never panic,
never hang, never read out of bounds, never allocate beyond a stated bound, round-trip where a codec exists,
agree with a reference where a differential exists. Seed from real captures and the fixtures. **Every crasher
becomes a committed seed and a root-cause fix.** The audit run spends the pass fuzz budget ([conventions §2](conventions.md#2-tiers-budgets-and-stop-rules) rule 5); the CI job's longer
budget is recorded, not run here.

## 4. Hardening invariants

Enumerate each security and resource invariant (A3's model is the input), then try to violate it and prove it
holds: truncated, oversized, malformed and spoofed input is rejected, not misparsed; auth and entropy failures
fail closed; a length field is bounded, not honoured into a gigabyte; caches, queues and cardinality caps
**drop or refuse** under a flood rather than grow; untrusted input never sizes an unbounded number of
goroutines; whatever must never cross planes (a read path that must not write, data that must land on one
sink only) is asserted by a test.

## 5. Benchmark harness

A `-benchmem` benchmark for every hot path the A0 plan or the design names (codecs, lookups, cache
operations, the serve loop through the harness, verify paths per algorithm), run `-count=10`, saved as the
baseline. **L1 builds and records them; [L2](L2-performance.md) tunes against them.** Where an authorised
reference exists, add the A/B benchmark and the differential corpus in the nested module.

## Definition of done

The ledger complete (every gap has a blocker and an artifact) — that part is always finished. Tests, harnesses
and fuzz targets are then built **in risk order** (the `type:test` items from A1, A3, A5 and A6 first; then
gaps on guarantees; then boundary-facing and concurrent shards; then the rest) until the budget in
[conventions §2](conventions.md#2-tiers-budgets-and-stop-rules) is spent. Every gap not closed becomes a
`type:test` issue. `go test -race -count=1 ./...` green and deterministic; fuzz targets with seed corpora;
benchmark baselines saved; every defect found has a root-cause fix and a regression test; A8 then runs against
this suite.

## Output

`<RUN>/test-ledger.md`: conventions header; baseline run; the ledger; the **defects log** (defect → root
cause → fix commit → regression test); the harness inventory (what each can and cannot simulate); the
**untestable-without-X** list, each with the artifact that would make it testable and a `type:test` issue.
Benchmark baselines go to `docs/audits/benchmark-baselines.md` (a standing file, updated in place by L1 and L2,
with date, hardware and Go version per table).
