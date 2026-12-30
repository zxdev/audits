# L2 — Performance and allocations

Make `<REPO>` measurably faster or leaner **where a profile says it matters**, and lock every win so it
cannot quietly regress. Allocation reduction is the main tool: in Go, allocations cost twice, once to make
and again in GC work, and the GC cost grows with the number of pointers the heap holds.

(Was the second half of the old L1. Runs after [L1](L1-test-harden.md), whose benchmarks are its baseline;
the old order optimised against benchmarks that did not exist yet.) A1's C lens reports performance
*defects* (quadratic work, N+1, a lock across I/O); L2 is tuning. Budget: the "any other pass" row of
[conventions §2](conventions.md#2-tiers-budgets-and-stop-rules).

**The rule that bounds it.** "Make it faster" without a profile is a request for a profile. Every change
names the **profile line that is its caller** (the [least-code](agents/least-code.md) rung-1 question,
answered with a measurement) and ships with a benchstat result. No measured win, no change.

## 0. Targets

- The performance **budgets** the design or scope states (latency, throughput, memory, a nightly window).
- The **hot paths**: from A0's plan, the design, and a profile of a realistic workload (the `cmd` binary on
  real or generated data, or the L1 harness at production-like sizes), not only microbenchmarks.
- A1's rows tagged `perf-defect` (quadratic work, N+1, a lock across I/O): L2 does not hunt for these again; it
  measures each one A1 confirmed and fixes or files it.
- If there is no stated budget and no path that dominates a realistic profile, record that, list the top
  three benchmarks as-is, and stop. That is a complete L2 run.

## 1. Measure (commands in [toolchains](toolchains.md#go))

1. **Baseline**: L1's saved benchmarks, `-count=10`, plus any missing hot-path benchmark (use
   `for b.Loop()` on Go 1.24+ and `b.ReportAllocs()`).
2. **CPU profile** on the realistic workload and on the top benchmarks: the top 20 by flat and by cumulative.
3. **Allocation profile**: `-sample_index=alloc_space` (bytes, drives GC frequency) and `alloc_objects`
   (count, drives allocation cost). Rank sites by both.
4. **Escape analysis** on the hot functions: `-gcflags='-m=2'` for why each value moves to the heap.
5. **GC share** in the realistic run: `GODEBUG=gctrace=1`; if GC CPU is under about 5 %, allocation work is
   for latency or memory, not throughput, and the report says so.
6. **Contention**, for concurrent code: `-mutexprofile` and `-blockprofile` on the concurrent benchmarks.
7. **Two-size check**: run the main operations at two input sizes; a time ratio worse than the expected
   complexity is measured evidence for an A1 `perf-defect` row, or a new defect A1 missed (record it as one).

## 2. Candidates

One row per candidate: site (`file:line`), what the profile shows (share of CPU, bytes, objects), call
frequency on the realistic workload, the proposed change, the expected gain labelled *verified* (a scratch
benchmark ran), *reported* or *inferred*, and the risk (API change, new failure mode, concurrency, code added).
Rank by profile share × frequency ÷ code added. Work the top of the list until the budget or the gains run out.

## 3. The allocation playbook

Check each hot site against this list, in rough order of how often it pays in house code. Each item is a
hypothesis until benchstat confirms it.

**Size it once.**
- Preallocate when the size is known or bounded: `make([]T, 0, n)`, `slices.Grow`, `make(map[K]V, n)`,
  `strings.Builder.Grow`, `bytes.Buffer.Grow`.
- Reuse instead of re-make: `s = s[:0]`, `clear(m)` on a map you will refill, `buf.Reset()`.

**Let the caller own the buffer.**
- The `Append` shape: `func (x T) AppendTo(dst []byte) []byte`, so a loop reuses one buffer. Use the stdlib's
  own: `strconv.AppendInt`/`AppendQuote`, `binary.BigEndian.AppendUint32`, `time.Time.AppendFormat`,
  `hex.AppendEncode`, `fmt.Appendf` (still boxes its arguments).
- Read into a reused buffer (`io.ReadFull(r, buf[:n])`), not `io.ReadAll`, on paths that repeat.

**Avoid conversions that copy.**
- A `string(b)` or `[]byte(s)` that **escapes** (stored in a field or global, returned, sent, captured)
  copies. One that does not escape usually does not: `m[string(b)]` and `string(b) == "x"` never allocate,
  and Go 1.27 also elided a non-escaping local `k := string(b); m[k]` at 5 and 64 bytes (verified with
  `testing.AllocsPerRun`, 2026-11-18). Measure the site rather than assume; keep data in one form along a
  hot path so the question does not arise.
- `unsafe.String` / `unsafe.Slice` only with a written proof that the bytes are never mutated for the life
  of the string, in a comment at the call; this is ask-first.

**Keep values off the heap.**
- Return structs by value rather than pointers to locals; small fixed arrays (`[16]byte`) instead of slices
  for fixed-size keys (house precedent: the 16-byte address key).
- Interface boxing allocates for most non-pointer values: avoid passing hot values through `any`,
  `fmt`, `errors.New` built per call (use sentinel errors), or `sort.Slice` (use `slices.SortFunc`).
- Closures that capture variables and escape move those variables to the heap; in a hot loop, pass values as
  arguments. `defer` inside a loop is not open-coded; move the body to a function.
- Logging on a hot path: `slog` with a level check (`logger.Enabled`) before building attributes.
- Range-over-func iterators allocate when the yield closure escapes (the iterator is not inlined); on a hot
  loop, check with `-gcflags=-m` and fall back to an index loop where it does.
- A `[]*T` costs an allocation per element and a pointer the GC must follow; a `[]T` holds the values inline.
  Prefer `[]T` with indices unless elements must be shared or are very large.

**Reduce what the GC has to scan.**
- A large, long-lived structure made of pointer-free types (no strings, slices, maps or pointers inside) is
  not scanned by the GC. Index into an arena (`[]byte` plus offsets, or `[]T` plus `uint32` indices) instead
  of holding millions of strings or pointers; this is often the largest win for caches and indexes.
- Intern repeated strings (`unique.Make`, Go 1.23+) when the same values recur millions of times.
- `strings.Clone` / `bytes.Clone` a small piece cut from a large buffer you keep, so the large one can be freed
  (a memory win, not an allocation-count win).

**Pool only what the profile proves.**
- `sync.Pool` for large, short-lived, similarly sized objects allocated at high rate (encode buffers,
  scratch structs), with a reset on Put, a size cap so one huge object is not pooled forever, and pointer
  types (`*[]byte`) so Put itself does not allocate. A pool with no benchmark showing the win is removed.

**Layout.**
- Field order to cut padding on structs held in large slices (`fieldalignment` from x/tools, run as a tool).
- Bounds-check elimination in tight loops (`-d=ssa/check_bce/debug=1`): hoist a `_ = b[n-1]`.

## 4. CPU and contention (briefly)

Algorithmic first (the two-size check and A1's `perf-defect` rows); then: inlining of the hottest small
functions (`-gcflags=-m`), a large critical section the mutex profile shows contended (snapshot under lock and
work outside it), sharding a contended map, a `bufio` size that matches the I/O, and regex compiled once at package scope. For a shipped
binary, **PGO** (`default.pgo` in the main package from a representative CPU profile) is a cheap build-level
gain; record it as an option with a measured result, never assume it.

## 5. Apply and lock

One change per commit, under [conventions §6](conventions.md#6-fixing):

1. Benchmark before (`-count=10`, saved), change, benchmark after; `benchstat before.txt after.txt`. Keep the
   change only if the target benchmark improves with p < 0.05 by a margin worth its code, and no other
   benchmark regresses. Report the delta with its spread, rounded to what the noise allows.
2. **Lock it.** An allocation win gets a test: `testing.AllocsPerRun` asserted equal to the new count,
   so a future change that adds an allocation fails
   the gate, not a dashboard. A CPU win gets its benchmark and baseline updated.
3. The commit body names the profile line, the benchstat delta, and the least-code rung.

**Runtime settings** (`GOGC`, `GOMEMLIMIT`, `GOMAXPROCS` in containers) are deployment, not code: measure,
then record the recommendation in the report and the operator docs. Do not set them in library code.

## Output

`<RUN>/performance.md`: conventions header; targets and budgets; the measurements (profiles summarised,
top sites with shares, GC share, two-size ratios); the candidate table with dispositions (applied with
benchstat delta and lock test / rejected with the measurement / not tried and why); runtime recommendations;
what could not be measured and what would make it measurable. Update `docs/audits/benchmark-baselines.md` in
place.
