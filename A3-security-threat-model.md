# A3 — Security review and threat model

The security-depth pass: start from what is worth stealing or breaking and work outward through every
boundary an adversary can reach. A1's C lens finds security defects opportunistically, line by line; A3 finds
the ones that only appear when you hold an attacker's position. Report-only until its fixes are approved.

Applies when `<REPO>` has a trust boundary. Inputs and budget from the A0 plan; the "any other pass" row of
[conventions §2](conventions.md#2-tiers-budgets-and-stop-rules).

## 0. Model before you hunt (main loop)

Write the model first; every finding hangs off it.

- **Assets**: keys, secrets, the trust root, credentials, user data, the corpus, availability.
- **Boundaries**: every point where input from a less-trusted party crosses in — network listeners, files
  written by others, CLI and env, IPC and sockets, outbound calls whose answers are trusted, records that
  are later rendered or executed.
- **Adversaries**, as positions: remote unauthenticated; authenticated but hostile; another local user;
  the host or operator's tools; a hostile or impersonated peer or server (for clients); supply chain (owned
  by [A4](A4-supply-chain.md), referenced only).

## 1. Lenses (one fresh agent per adversary position)

Each is an [`audit-lens`](agents/audit-lens.md) agent.
At tier M up to three lenses; at L up to four (tier S has no trust boundary by definition, so A3 runs there
only if A0 overrides, with one lens). Each lens takes one position,
the model, and the code, and asks for every boundary that position reaches (STRIDE-lite), with `file:line`:

- **Spoofing**: how is identity checked; can it be bypassed, replayed, confused between purposes? Does auth
  or entropy failure fail **closed**?
- **Tampering**: is crossing data authenticated before it is trusted or acted on? MAC before decrypt; the
  verification result actually gated on; constant-time comparison for secrets (`crypto/subtle`).
- **Repudiation**: is a security-relevant action logged, without logging the secret?
- **Disclosure**: secrets at rest, in logs, error strings, process args, core dumps, memory longer than
  needed; timing and error-message oracles.
- **Denial of service**: allocation, recursion, goroutines or work driven by untrusted sizes and counts;
  algorithmic blow-up; missing limits on connections, request size, rate.
- **Elevation**: path traversal, symlink following, injection (SQL, command, template), capability confusion,
  a lower-trust path reaching a higher-trust operation.

Where cryptography is present, one lens also covers: CSPRNG only (`crypto/rand`); nonce uniqueness per key;
KDF choice and cost; key generation, storage (encrypted at rest, file modes), rotation and destruction;
algorithm agility an attacker can steer; domain separation between signing purposes; no home-made primitives.

Secrets and config: never in code, logs, error strings or committed files; not echoed from env or flags; not
passed as a process argument on a shared host; least-privilege file modes.

Each lens returns at most 12 candidates in the [finding form](conventions.md#4-the-finding-form-and-verdicts),
each with an **attack scenario** (position → steps → impact) in its Warrant.

## 2. Verify

[Skeptic economy](conventions.md#5-skeptic-economy); every CRITICAL and HIGH gets a proof of concept run
against a **copy**. A DoS claim is CONFIRMED by a measured number (bytes allocated, seconds spent) from a
crafted input, not by reading.

## 3. Fix (owner-approved)

Security-boundary changes are always ask-first ([conventions §6](conventions.md#6-fixing)). Present the
CONFIRMED set with the proposed fixes; apply what the owner approves; each ships the PoC turned into a
regression test. Tests A3 wants but cannot build in budget (a fuzz target, a resource-bound harness) go to
[L1](L1-test-harden.md) as `type:test` issues.

## Output

`<RUN>/threat-model.md`: the conventions header and top line; the **model** (assets, boundary map,
adversary positions) — this part is the standing artifact the next run starts from; the findings table ranked
CRITICAL > HIGH > MEDIUM > LOW; prose with the attack scenario and PoC path for each CONFIRMED HIGH+; refuted
list; coverage (positions × boundaries examined). Issue labels per [conventions §8](conventions.md#8-issues);
the detail of an unfixed finding in a public repo goes in the issue, not the file
([conventions §10](conventions.md#10-public-repos)).
