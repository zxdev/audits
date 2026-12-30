# Case study: keystore

[keystore](https://github.com/netstar-labs/keystore) keeps signing keys and secrets encrypted in one file, with a
command, a Go library and a signing agent. It is about 2,700 lines of production Go. It was built in an evening,
reviewed, tagged v0.1.0 locally, and then audited before anything was published.

**Like [quill](case-study-quill.md), it ran the prompts this suite grew out of, not this version.** It is the smaller
example, and the one to read if your project handles secrets.

| | |
|---|---|
| **Already fixed before the audit** | 4 bugs, from an independent review before the tag |
| **Defects the audit then found and fixed** | 34, of which 6 were in scripts, CI or tests |
| **Breaks in the cryptography** | none found |
| **Planted bugs the tests caught** | 63.1 % → 90.9 % of 417 |
| **Time from first audit fix to v0.2.0** | 17 h 42 min |

The figures are keystore's own. The 34 are the 30 numbered rows of its
[defects log](https://github.com/netstar-labs/keystore/blob/v0.2.2/docs/audits/defects-log.md) and 4 more from the
re-check before release. Most were rated low.

## What it found

- **A key that never expired.** A negative time limit on the signing agent switched expiry off without a word. The
  agent went on signing.
- **A private key others could read.** `export-priv > key.pem` created the file with the shell's default permissions.
- **Signing with the wrong key.** The file's "current key" setting is not protected against editing. Change it, and
  `sign` used a different key and reported success. Fixing that fully meant a new file format, so the owner chose a
  smaller answer: `sign` now names the key it used, and `-expect-fp` refuses any other.
- **"Bad signature" looked like "could not check".** `verify` returned the same exit code for both.
- **A 16 MiB file that needed 3.7 GB of memory** to list.
- **An error that looked like success.** On a failure the library returned a signer that was not nil but did not work.
  No reviewer saw it. Mutation testing did.

## Two checks worth copying

**A second implementation from the document alone.** One agent was given the format specification, never the code, and
wrote its own decrypter. It opened the real files, which is good evidence that the specification is complete. It also
turned up several places where the wording was too loose, and those were fixed.

**Planting bugs.** 417 small faults were put into the security-critical code one at a time to see whether any test
noticed. At first 154 got through; after new tests, 38. Each of the 38 has a written reason, such as "makes no
observable difference" or "needs a second user account".

## What the skeptics did

Every finding from the first four passes went to a fresh skeptic, and so did nearly every fix. They dismissed a few claims
outright, for example that the agent would leave keys in a core dump, which Go does not write by default. They
downgraded others. Several findings were confirmed and then **documented instead of fixed**, with the reason recorded.

## What is missing

- **No token figure.** keystore publishes one, but it appears to leave out the subagents and may count some messages
  more than once. It is left out here until it has been recounted.
- **Some raw reports were not kept**, the security and supply-chain ones among them. The findings and verdicts survive;
  the full reports do not. This suite now keeps a record for every pass.
- **Not everything was run.** Its
  [open items](https://github.com/netstar-labs/keystore/blob/v0.2.2/docs/audits/open-items.md) page lists what was not.

## See for yourself

- [Audit index](https://github.com/netstar-labs/keystore/blob/v0.2.2/docs/audits/README.md)
- [Every finding, its verdict and what happened to it](https://github.com/netstar-labs/keystore/blob/v0.2.2/docs/audits/audit-findings.md)
- [The mutation record](https://github.com/netstar-labs/keystore/blob/v0.2.2/docs/audits/mutation-hardening.md)

*Read next:* [Case study: quill](case-study-quill.md) · [User guide](userguide.md) · [All the prompts](../README.md)
