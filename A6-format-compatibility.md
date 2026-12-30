# A6 — Format compatibility and version skew

Establish what happens when **two versions of `<REPO>` meet**, and make every format change fail loudly at
build time on the machine of whoever makes it, instead of quietly at runtime on somebody else's. The failure
class is specific:

> A node at version N+1 writes a payload. A node at version N decodes it as the old shape. **The result is
> not an error. It is a wrong value, accepted.**

Applies to any repo with a wire protocol, on-disk format, cache file, checkpoint, or a hash that is stored or
decides placement. Report-only, with one prescribed remediation: A6 **lands golden tests**, because a report
that says "this could break" without pinning it changes nothing. A6 also rules on every A1 dedup candidate
marked `defer: A6`. Budget: the "any other pass" row of [conventions §2](conventions.md#2-tiers-budgets-and-stop-rules).

If the build followed [B1 §3](B1-build-prompt-template.md#3-normative-sections), the goldens exist already:
A6 then verifies the inventory is complete and mutation-checks each golden (§2), and stops.

## 0. Inventory every encoded artifact

Anything whose bytes outlive the process that wrote them, or cross a version boundary:

| Artifact | Examples |
|---|---|
| wire frames | request and response payloads, headers, framing |
| persisted records | segment and table formats, manifests, journals, indexes, state files |
| probabilistic structures | bloom and cuckoo filters: the bits are a format |
| placement hashes | anything deciding which node or shard owns a key |
| derived identity | content hashes, dedup keys, cache keys, etags |
| versioned config | lockfiles, schema descriptors, membership records |

**Placement and filter hashes are usually forgotten.** A changed hash relocates every key or invalidates
every filter, with the same silent-wrong-answer signature as a changed payload.

## 1. Five questions per artifact

1. Does it carry a version? If not, how is skew detected, or is it not?
2. What is safe to change? (In tag-dispatched protocols, *adding* a type is usually safe: an unknown tag is
   rejected. Establish that it holds here.)
3. What is unsafe? (Changing the layout inside an existing type: the receiver cannot know.)
4. Is mixed-version operation normal? Rolling upgrades, replicated clusters and independently upgraded
   clients make mixed versions the normal state during every release.
5. What is the blast radius of a silent change? For a filter, a false negative is a lost read. For a
   placement hash, every key moves at once. State it.

## 2. Pin the formats

A golden test per artifact, **next to the code that produces it**. The rules:

- **Never hand-write a golden.** Run the encoder once, inspect, paste. (Every hand-written expectation in a
  real run was wrong.)
- **A golden computed by the code under test is a tautology.** Paste the bytes; keep a `TestPrintGoldens`
  that logs them (`go test -run TestPrintGoldens -v ./pkg`) and always passes.
- **Mutation-check each golden**: reorder two fields or flip a constant in the encoder (in a copy or a
  scratch commit), confirm the test fails, revert. A golden that has never failed has not been shown to work.
- **The failure message is half the test.** It says what was done and forbids the repair that reintroduces
  the bug: *"X ENCODING CHANGED. This is a wire-format break: a node at the old version will decode these
  bytes as the old shape and accept a wrong value. If intended, it needs a NEW type, not a new shape for this
  one. Do not re-record this golden to make the test pass."*
- Hashes: pin the output for a few fixed inputs, including empty and a high-bit-set case, and say in the
  message what a change breaks ("every bloom filter on disk was built with the old one").

## 3. Merge or pin

The same function implemented several times. This table is the classifier both passes use: A1 applies it
to decide what to defer here, and A6 rules on the deferred items (the persisted-format row) plus any copies
of format code A6's own inventory finds. Ask what kind of thing it is first:

| Kind | Example | Call |
|---|---|---|
| a persisted format | a hash whose output is on disk or decides placement | **do not merge**; pin each with its own golden and rename so different functions do not share a name |
| a pure function with one right answer | a prefix-end bound, a clamp | **merge**: divergence is all cost |
| a shared mechanism | an accept loop, a retry policy | **merge**: duplication costs fixes applied to one copy only |

**A name collision across different implementations is itself a finding** (three `mix64`s computing three
results is how a well-meant consolidation silently changes a persisted hash). Renaming is cheap and is done
here. Record each call and its reason; a refusal to merge, written down, stops the next reader re-raising it.

## Output

`<RUN>/format-compatibility.md`: conventions header; the inventory (artifact · version? · safe changes ·
silent-change consequence); the skew verdict (and whether mixed versions are normal); the goldens added or
verified, each with its mutation check (one mutation per golden; these are not counted against A8's mutant
budget); the merge/pin calls, including every `defer: A6` from A1. Goldens land as commits per
[conventions §6](conventions.md#6-fixing); renames of format code go through
[`audit-fixer-v2`](agents/audit-fixer-v2.md)'s A6 exception (golden first, still byte-identical after); a rename
that touches exported API is ask-first.
