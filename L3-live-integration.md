# L3 — Live integration (outward)

Exercise `<REPO>` against **real external systems** in a build-tagged tier, to catch what a hermetic harness
structurally cannot: the non-conforming real peer, the real data shape, the warm cache, the real timing. Then
**distil every find into a hermetic regression** in [L1](L1-test-harden.md)'s suite. Live finds it; hermetic
locks it down. Live complements, never replaces, the gate.

Applies when `<REPO>` talks to something it does not run. For `<REPO>` itself as a multi-node deployment, see
[L3b](L3b-cluster-topology.md). Budget: the "any other pass" row of
[conventions §2](conventions.md#2-tiers-budgets-and-stop-rules); **one platform, one run** inside the audit.
The tier then runs on a schedule in CI, outside the session.

## Rules

1. **Doubly opt-in.** Every file carries `//go:build integration`; every test also `t.Skip`s unless
   `<PROJECT>_LIVE=1`, and refuses `-short`. A stack without build tags (Swift) keeps the tier in its own test
   target, with every suite conditional on that variable ([toolchains](toolchains.md#swift)). It must be impossible to run by accident.
2. **Politeness before coverage.** Low request rate, exponential backoff, serialised, a delay between calls.
   Never a load test of someone else's infrastructure. Pace per target, shuffle the
   order, and never loop one set. Rates and volumes are pre-approved
   in the A0 plan.
3. **Environment failure is a skip, not a fail.** A per-target reachability pre-check; down, moved or
   rate-limited → `Skip` with the precise reason. Only an assertion about `<REPO>`'s own behaviour fails.
4. **Distil.** A live-found defect without a hermetic regression is an unfinished fix.
5. **Authorisation.** Anything beyond passively reading a public endpoint (probing, enumerating, mutating,
   measuring) runs only against your own or explicitly authorised targets.

## The target catalogue

`docs/audits/live-targets.md` (standing): per target, category, **why chosen**, expected outcome,
last-verified date, fallback, and the **pacing** the A0 plan approved (requests per second, total volume).
At most 10 targets per audit run ([conventions §2](conventions.md#2-tiers-budgets-and-stop-rules)); if the tier
does not exist yet, the audit run builds phases 0–1 and files the rest as issues. At least one **known-bad** target that must fail as expected, and known-good
ones. The catalogue is data that drifts; tests tolerate drift by skipping, and the run report lists it.

## Phases

0. **Scaffold**: the tag, the env guard, the reachability pre-check, the skip-vs-fail classifier (tested:
   an unreachable target must skip), the catalogue, and a **record mode** that captures responses so any
   failure can be diagnosed offline.
1. **Conformance**: the core function against real targets — real success, real error-versus-empty, the
   catalogue's edge shapes.
2. **Interop**: real non-conforming peers and fallback paths; prove fallbacks engage and invariants survive.
3. **Transports**: each secure or alternate transport against a real endpoint.
4. **End to end**: the `cmd/` binary against live dependencies, including any bootstrap step on real
   upstream data. Re-assert the hermetic isolation invariants against live behaviour.
5. **Distil**: each find → a hermetic regression using L1's harnesses.

## CI

A scheduled job (nightly or weekly), not per-PR: `-tags integration`, `<PROJECT>_LIVE=1`, serialised, generous
timeout, in a non-blocking lane, so a third-party outage cannot red the main pipeline while a genuine
`<REPO>` failure still alerts, distinct from a skip.

## Output

`<RUN>/live-integration.md`: conventions header; per target `pass | skip(reason) | fail` with record-mode
captures for failures; catalogue drift; the **live-found → hermetic-locked** defect log; the CI job spec;
what the tier does not reach.
