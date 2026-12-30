# B2 — Gate review (one phase's diff, fresh eyes)

Run at every build gate, after the conventions gate and the phase's own criteria are green and before the
gate report goes to the owner. Fresh agents review **only this phase's diff** for the four classes that
passed every tool gate in past builds and were found later by the torture chamber: doc drift, unnecessary or
duplicated code, untested failure variants, and concurrency or lifecycle defects
([B1](B1-build-prompt-template.md) has the counts). Catching them here costs a commit; catching them in A1
costs a skeptic, a fix and a re-validation each.

B2 is not A1. It reads a diff, not the repo; it has a small budget; it runs inside the build, so its fixes
are build work. A1 still runs after the build, in a fresh session, and should find less.

## Inputs

- `<BASE>..<HEAD>`: the previous gate's commit to this one (for the first gate, the scaffold commit, or the
  repo's root commit if there was no scaffold). The first gate creates `docs/gates/`.
- A starting ID for each reviewer (`B2-1`, `B2-21`, `B2-41`), so parallel IDs do not collide.
- The build prompt's text for this phase, and the read-first documents the phase cites.
- Budget: the B2 row of [conventions §2](conventions.md#2-tiers-budgets-and-stop-rules).

## 1. Review

Launch [`gate-reviewer`](agents/gate-reviewer.md) agents, concurrently, with the diff, the phase text and
the repo path. **Nothing else**: not the build session's reasoning, not its notes, not its summary of what it
did. Lenses by tier:

| Tier | Agents and lenses |
|---|---|
| S | one agent: docs + least-code + correctness |
| M | two: (docs + spec) · (least-code + correctness) |
| L | three: docs + spec · least-code · correctness (concurrency and lifecycle first) |

Each returns at most 8 candidates per lens in the finding form.

## 2. Spot re-run of the gate report

Before the report is written, one of the agents (or a fourth, at L) re-runs **two** of the phase's claimed
measurements or commands chosen by the reviewer, not the builder, and compares the output with the builder's
draft. A mismatch is a HIGH candidate. This is the cheapest check that the gate is not self-graded.

## 3. Verify and fix

- The builder **does not rule** on candidates. Each goes to an [`audit-skeptic-v2`](agents/audit-skeptic-v2.md)
  per the [skeptic economy](conventions.md#5-skeptic-economy) (in practice: one batch skeptic per lens, one
  each for HIGH).
- CONFIRMED and PLAUSIBLE findings are fixed in this phase, before the gate report, under
  [conventions §6](conventions.md#6-fixing). A finding that needs the owner goes to the report's decisions.
- REFUTED findings are listed with their reason. No second review round: if fixes rewrote more than a third
  of the phase diff, the next gate's B2 covers them.

## Output

A section of the gate report, `docs/gates/G<n>.md`:

```markdown
## B2 review (<lenses>, <agents> agents, <skeptics> skeptics, <wall-clock>)
| ID | Lens | Title | Sev | Verdict | Disposition (commit / decision / refuted: reason) |
Spot re-run: <command> → builder <x>, reviewer <y> · <command> → …
Not read: <what the reviewers said they did not cover>
```

Also append the count by lens to `docs/gates/b2-tally.md` (one row per gate). Over a build, the tally shows
which lens earns its cost; A0 reads it when it plans the post-build audit.
