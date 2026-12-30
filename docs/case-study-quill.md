# Case study: quill

[quill](https://github.com/netstar-labs/quill) is an append-only log for Go: a library and a command, about 6,150
lines of production code, no dependencies. It was built from a written prompt, released as v0.1.0, then audited and
hardened into v0.2.0. Everything the audit wrote down is public.

**Read this first: quill ran the prompts this suite grew out of, not this version.** It shows what the method finds
and what it cost without a budget. Whether v0.1.0 of the suite finds as much for less is not shown here.

| | |
|---|---|
| **Findings put to skeptics** | 304: 258 confirmed, 20 plausible, 26 refuted |
| **Change between v0.1.0 and v0.2.0** | 188 files outside `docs/`, in 304 commits |
| **Planted bugs the tests caught** | write path 80.1 % → 96.3 %; recovery and retention 60.1 % → 94.5 % |
| **On-disk format** | unchanged throughout |
| **Cost to v0.2.0** | 7 days, 1.85 billion tokens logged, 94 % of them cache reads |

The findings row is our own tally of the summary tables in each pass's record. Most findings are small: many are
missing tests or wrong sentences. The other figures are quill's own.

## What it found

The build was green and the first audit round had already been fixed when these turned up.

- **A corrupt marker file crashed every reader.** An offset of 2^63 or more in `quill.tail` caused a panic instead of
  the documented "corrupt" error.
- **A writer could not restart** while a consumer it was configured to protect was still running.
- **`quill tail -follow` printed nothing** until 4 KiB of output had built up.
- **A 16 MiB read limit did not limit memory.** It counted payload bytes only, so a read of 17 million tiny records
  peaked at 2.78 GB. Mutation testing found this one.
- **A mistyped archive path could overwrite files.** `quill archive -to <dir>` wrote into any populated directory and
  replaced files whose names looked like its own.

The first three were rated high, and all five are fixed.

## The finding that was thrown out and came back

Delete quill's lock file while a writer is running, and a second writer can open the same log. The two then overwrite
each other's acknowledged records, and `quill check` still says the log is healthy.

The [security pass](https://github.com/netstar-labs/quill/blob/v0.2.2/docs/audits/reference/threat-model.md)
reproduced it, and its skeptics still **refuted** it, two votes to one: whoever can delete that file already has write
access, which is outside the threat model.

The [silent-degradation pass](https://github.com/netstar-labs/quill/blob/v0.2.2/docs/audits/passes/silent-degradation.md)
asks a different question: where does a promise lapse without anyone being told? It met the same behaviour, both its
skeptics **confirmed** it, and it was fixed. The first writer now notices at its next flush and stops. A second writer
that opens before that flush is still not prevented, and the record says so.

Two things follow. A refuted finding is worth keeping, with its reason. And one careful pass is not a substitute for
several that ask different questions.

## What the skeptics did

They dismissed 26 findings of 304, about one in twelve. That is fewer than you might expect from the idea of a trial.
On this repo their larger effect was on the fixes: each was attacked in turn, and some were rejected and redone. One
needed three attempts.

They did not see everything. Two late batches went in on the owner's approval with no skeptic, and a few fixes were
finished by hand without a second check. The
[summary](https://github.com/netstar-labs/quill/blob/v0.2.2/docs/audits/summary.md) lists them.

## Beyond the tests

A real Linux machine was crashed four times in mid-write. Every record quill had acknowledged came back each time, in
order; the longest run held 44 million.
([Power loss, for real](https://github.com/netstar-labs/quill/blob/v0.2.2/docs/audits/reference/power-loss.md))

## What it cost

| To the v0.2.0 tag | Model calls | Tokens |
|---|--:|--:|
| Design and build | 2,410 | 278 million |
| Audit, hardening and release | 21,753 | 1,569 million |
| **Total** | **24,163** | **1,847 million** |

Subagents made 94 % of the calls. These are tokens as logged, not money: a cache read costs a small fraction of fresh
input. The first audit round ran inside the build session, so it is counted under the build.

**If you count your own**, count each message once. Claude Code writes a message over several lines and repeats its
token count on each; adding up every line here gave 1.95 times the real total. Include the subagents' transcripts too.
The [method](https://github.com/netstar-labs/quill/blob/v0.2.2/docs/presentation/token-usage.md) is written up.

## What changed in the suite because of runs like this

| In quill | In this suite |
|---|---|
| no overall limit; a week from first commit to v0.2.0 | a [budget](../conventions.md#2-tiers-budgets-and-stop-rules) per pass and a target per repo |
| a second full round of the main audit | one round, with every part of the code assigned at the start |
| up to four skeptic votes on a finding, whatever its severity | [skeptics spent by severity](../conventions.md#5-skeptic-economy) |
| about 16,500 lines of audit records | a one-screen summary and a table; prose only for serious findings |

By the suite's rules quill would probably be tier M, with a target of two 8-hour days of agent time. That is a target.
Nobody has run it yet.

## See for yourself

- [Audit summary](https://github.com/netstar-labs/quill/blob/v0.2.2/docs/audits/summary.md): one page, including what is
  still open and what was not run
- [How the audits were run](https://github.com/netstar-labs/quill/blob/v0.2.2/docs/audits/README.md), with every record
- [The prompt that drove them](https://github.com/netstar-labs/quill/blob/v0.2.2/docs/design/audit-prompt.md)

*Read next:* [Case study: keystore](case-study-keystore.md) · [User guide](userguide.md) · [All the prompts](../README.md)
