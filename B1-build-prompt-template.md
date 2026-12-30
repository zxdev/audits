# B1 — Build prompt template

How to write a build prompt: the sections every one carries, and the rules that move the cheap part of the
audit into the build. Copy the skeleton in §9, fill it, run [B0](B0-build-prompt-review.md) on it, then hand it
to a fresh session.

**Why these rules.** After two builds that ended with every gate green, the first torture
chamber still confirmed 61 distinct findings. Counted by why the gates missed them: doc drift 17,
over-built or duplicated code 15, untested error paths and edge variants 15, concurrency and lifecycle 6, spec
problems 6. Not one was a crash-durability bug, an unwired symbol or a tautological test: the tool gate,
the crash simulator and the "a guarantee without a test is not done" rule worked. So this template does not
add more tool gates. It adds the review those four classes need, at the phase where each was introduced.
(Counts from the 2026-11-18 classification of those two builds' first audit rounds; class mapping is
judgement, labelled inferred.)

## 1. Header

- One paragraph: what is built, who uses it, what it must never do.
- **Read first**: the scope, design and decisions documents, in order, each with one line on what it is for.
  The prompt says *how*; those say *what*.
- **Owner decisions**: every open question, with a placeholder the owner fills before the run
  (`O1 apex rule: <icann | private>`). B0 produces this list.
- **Tier** ([conventions §2](conventions.md#2-tiers-budgets-and-stop-rules)) and the target build duration.

## 2. Rules

Link, do not restate: the gate is [conventions §7](conventions.md#7-the-gate) (or the repo's `hack/gate.sh`,
which must cover it); claims are labelled per [conventions §4](conventions.md#4-the-finding-form-and-verdicts).
Then the repo-specific rules: dependency policy, commit identity, what to ask rather than assume. Add these
four, which are the ones builds skip:

1. **Docs are written in the phase that builds the thing they describe**, never in a final docs phase. A
   doc written from memory at the end is where drift comes from.
2. **When a decision lands, the same commit greps the docs for the statement it supersedes** and fixes it.
   (Five of one build's 11 doc-drift findings were docs left stale by a later decision.)
3. **Every stated limit is mechanical.** "Stdlib only" is a gate step (`go.mod` has no `require`); "no file
   over N lines" is a gate step; "every flag is read" is a test. A rule with no mechanism is a wish.
4. **No exported symbol, flag, config field or interface without a caller today**
   ([least-code](agents/least-code.md)). The builder names the rung in the commit body.

## 3. Normative sections

The formats, write path, read path, recovery and CLI the builder must implement exactly. For each encoded
artifact (wire frame, on-disk record, hash that is stored or decides placement), the section names the
phase in which its **goldens are generated and pasted** (never hand-written; the generator pattern is in
[A6 §2](A6-format-compatibility.md#2-pin-the-formats)). A6 later verifies; it should not have to create them.

## 4. Guarantees and their tests

One table, the yardstick A7 will later audit against:

| ID | Guarantee (quoted from scope) | Test(s) | Phase | Operator signal |
|---|---|---|---|---|
| G1 | a crash at any point leaves the last published state intact | T3, T27 | 2 | `last_publish_age_seconds` sampled at scrape |

The **operator signal** column is A5 moved left: for each guarantee, how someone on call would see it lapse
(a metric sampled at scrape time, a health field, a `warn` log), or "none, deliberately" with the reason.

## 5. Test clauses and the failure-variant matrix

Each test clause names its **variants**, not just its path. A clause that says "reads racing retention
deletes" was green while the sibling paths (a Reader, rather than Open; Close, rather than delete) were not
tested. Every public entry point and every CLI flag gets, unless the clause says why not:

| Input class | Variants |
|---|---|
| absent | nil, empty, zero value, missing file, missing directory |
| range | zero, negative, one, max, max+1, the documented cap and cap+1 |
| text numbers | `1e6`, `12abc`, `0x10`, `-0`, leading/trailing space, overflow |
| damaged | truncated at every boundary, corrupt middle, wrong version, a directory where a file is expected, a symlink, a FIFO |
| resources | `Close` returns an error, `ENOSPC`, `EMFILE`, `EIO`, a write that is short |
| hostile | oversized length field, duplicate keys, invalid UTF-8, a crafted input that forces quadratic work |
| state | after a failed operation (rotation, open, publish), the next operation still behaves; after a crash, recovery |

A row that does not apply is struck through with the reason, so the reader sees it was considered.

## 6. Concurrency and lifecycle matrix

For every type documented as safe for concurrent use, or that owns a descriptor, goroutine or lock:

- a concurrent-use test under `-race` that exercises every method the docs call safe;
- `Close` while a reader, iterator or handle derived from it is live, and use after `Close`;
- the descriptor count after every **failed** open and every early return (not only on success);
- goroutines stopped on `Close` and on context cancel (count before and after);
- slices or maps handed to a caller or a reader are not mutated in place afterwards (aliasing).

## 7. Phases and gates

- **A phase is at most about one working day of agent time** (an estimate, labelled). A larger phase is split.
- **A gate has at most about 10 criteria.** Each names its command or measurement and the value that fails
  it. Performance numbers name the hardware.
- **Each gate runs, in order:** the conventions gate; the phase's own criteria; the docs written this phase;
  [B2](B2-gate-review.md) on the phase diff; fixes for B2's confirmed findings; the gate report. Then stop
  for the owner.
- **The build does not audit itself.** The last phase ends with a hand-off: `docs/audits/NEXT.md` naming
  [A0](A0-audit-planner.md) for a fresh session, with the guarantees table (§4) as A7's yardstick. Do not
  put "run A1" inside the build session.

## 8. The gate report

`docs/gates/G<n>.md`, at most two screens: what was built; the gate output (commands and the decisive lines);
each criterion pass/fail with its number; B2's candidates with dispositions; one-line decisions; assumptions
made where the prompt was silent; open risks. Every claim labelled. Then stop and wait for approval.

## 9. Skeleton

```markdown
# <name> — build prompt

<one paragraph: what, for whom, what it must never do>

## Read first
1. docs/design/scope.md — what to build
2. docs/design/decisions.md — choices already made (do not re-open)

## Owner decisions
- O1 <question>: `<option a | option b>`

## Tier and duration
<TIER>; target <n> phases of about a day each.

## Rules
- Gate: <link to conventions §7 or hack/gate.sh>. Claims labelled verified / reported / inferred.
- <dependency policy> · <commit identity> · ask rather than guess on formats, hashes and key rules.
- Docs in the phase that builds them · decision lands → fix superseded docs in the same commit ·
  every stated limit is a gate step or a test · no symbol without a caller (name the least-code rung).

## Normative
### Format <x> (goldens generated in phase <n>)
### Write path · Read path · Recovery · CLI

## Guarantees and their tests
| ID | Guarantee | Test(s) | Phase | Operator signal |

## Tests
<clauses, each with its variants or "standard matrix (B1 §5) except …">
<concurrency and lifecycle clauses (B1 §6) per type>

## Phases and gates
### Phase 1 — <name>
Build: … · Docs: … · Goldens: …
**G1:** 1. <command> → <expected> … (≤ 10) · B2 lenses: <docs, least-code, correctness>

### Phase <last> — hand-off
Write docs/audits/NEXT.md for A0 in a fresh session. Stop.

## Gate report
docs/gates/G<n>.md per B1 §8.

## Out of scope — do not build
```
