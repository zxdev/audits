# A8 — Test strength (bounded mutation testing)

Coverage says a line ran; it does not say a test would notice if the line were wrong. A8 makes small,
deliberate faults in the code that matters most and counts how many the suite catches. A surviving mutant is
either a missing assertion (fix: a test) or code whose behaviour nothing depends on (fix: delete it).

Runs after [L1](L1-test-harden.md) in the same wave, so survivors become L1 tests at once. Applies at tier M
and L, and at S only for security or durability code. **Bounded by design**: the mutant budget in
[conventions §2](conventions.md#2-tiers-budgets-and-stop-rules) (≤ 30 at S, ≤ 60 at M, ≤ 150 at L) is spent on the
riskiest code, not spread thin. (one repo's 417 hand mutants found real weaknesses; most of the value sat in
the security-critical packages, which is where the budget goes.)

## 0. Choose the targets

From A0's shard risk ranking and the build prompt's guarantees table: the packages whose silent failure is
worst (auth and crypto checks, parsers at a boundary, recovery and durability paths, accounting and limits).
List the target functions and how many mutants each gets. Everything else is out of scope and the report
says so.

## 1. Make the mutants (in a copy)

Work in a `git worktree` or copy in the session scratchpad, never the repo tree. Each mutant is **one textual
change to one production line**, chosen for plausibility, not volume:

| Operator | Example |
|---|---|
| boundary | `<` ↔ `<=`, `n-1` ↔ `n`, `len(b) > max` → `len(b) >= max` |
| negate or drop a check | remove an `if err != nil` return; `!ok` → `ok`; delete a length or bounds check |
| swap | two arguments of the same type; two fields in an encoder; `min` ↔ `max` |
| constant | change a limit, a timeout, a version byte, a mode bit |
| remove an effect | drop an `fsync`, a `rename`, an `Unlock`, a `clear()` of a secret, a `Close` |
| return | return the zero value, return `nil` error on the failure path |

Record each mutant as `M<n> file:line operator before → after`. A mutant that does not build is rewritten,
never counted. An **equivalent** mutant (no observable difference possible) is marked and excluded, with the
one-line reason; claiming equivalence is a judgment a skeptic may check.

## 2. Run

Store each mutant as a patch (`mutants/M<n>.patch`, made with `git diff` after editing the line in the
worktree, then `git checkout -- .`). The loop below is Go's; [Swift's](toolchains.md#swift) is in toolchains, and other
stacks put their one-package test command in it. For each: apply, run the package tests with a timeout of three times the
package's normal test time, record **killed** (a test failed or the test timeout fired) or **survived**, revert.
In the worktree:

```sh
for p in mutants/M*.patch; do
  git apply "$p" || { echo "$p does-not-apply"; continue; }
  if go test -count=1 -timeout=<3x>s ./<pkg> >/dev/null 2>&1; then r=survived; else r=killed; fi
  echo "$(basename "$p" .patch) $r" >> results.txt
  git checkout -- .
done
```

Add `-race` for concurrent code and the crash-simulation or golden suites that cover the mutated line. A
mutant that does not build shows as `killed`: check each killed mutant's output once for a build error and
rewrite those.

Score = killed / (killed + survived), per target package. Report the number; there is no set threshold
yet. The survivors are the result.

## 3. Act on the survivors

For each survivor, decide with the [least-code](agents/least-code.md) question first: *does anything depend
on this line's behaviour?*

- **Yes** → a test that kills it: written, shown to fail with the mutant applied and pass without it,
  committed under [conventions §6](conventions.md#6-fixing). This is L1 work done in the same wave.
- **No** → the line or check is unnecessary; propose deleting it (an A1-style finding, verified per the
  [skeptic economy](conventions.md#5-skeptic-economy)).
- **Cannot test without X** (a real disk, a second process, a clock seam) → the L1 untestable-without-X list,
  with the artifact needed, and a `type:test` issue.

## Output

`<RUN>/test-strength.md`: conventions header; targets and budget; per package: mutants, killed, survived,
equivalent, score; the survivor table (`M<n> · file:line · operator · disposition: test <commit> | delete
<finding> | untestable: <X>`); what was out of scope. Keep the mutant list in `<RUN>/mutants.txt` so the next
run re-applies the same set and shows the score moving.
