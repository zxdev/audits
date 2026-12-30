# Audits — a fair trial for your code

*Every line is presumed innocent. Every accuser has to prove it.*

## The scene

It is late. The tests are green, the build is green, even the little badge in the README is green. An AI wrote
most of it, another AI looked it over and said "this looks great!", and somewhere in the middle of all that
greenness a file that failed to save is quietly telling everyone it went fine.

Nobody lied. Nobody asked the right question, either. Green only means that nothing *you thought to check* is
broken.

So you ask an AI to review the code, and it hands you forty problems. Eleven are real. Nine are matters of
taste. The rest are about a function that does not exist. Now you have two jobs.

## The courtroom

This suite settles the matter the old-fashioned way. It holds a trial.

- **The investigators** go in first. Each has one obsession: this one only cares about crashes, that one only
  about whether the docs tell the truth, another walks around pretending to be a burglar. They touch nothing.
  They come back with accusations, each with an address: this file, this line, this is how it goes wrong.
- **The defence** gets every accusation, and never hears the investigator's theory, only the charge. Its whole
  job is to get your code acquitted. If there is reasonable doubt, the case is dismissed.
- **The carpenter** sees only what survives. One conviction, one repair, one commit, and for a change in
  behaviour, first a test that fails, so that everyone can watch it start passing.
- **The bailiff** stands at the door with a list. Formatting, linting, tests, the lot. Nothing leaves the
  building without getting past the bailiff, and the bailiff does not accept "it should be fine".
- **The clerk** writes it all down, including the acquittals. No double jeopardy: a charge that was thrown out
  stays thrown out, unless somebody turns up with new evidence.

The main trial is called the *torture chamber*. Do not be alarmed. It is the accusations that get tortured, not
the code.

## What it actually is

A folder of Markdown. Twenty-one prompts, a handful of agent definitions, some language manuals and two pages of
shared rules, which an AI coding agent such as Claude Code reads and carries out on *another* repository. There
is nothing to install and nothing running in the background. The prompts cover the whole life of a project:
interviewing you about the idea, scoping it, writing the build instructions, reviewing each phase, auditing the
result, hardening the tests and shipping the release.

## The unusual part

Most review tools are proud of what they find. This one is just as interested in what it **throws away**, and in
what it **never got to**. Findings are guilty only after someone has honestly tried to clear them, and every
report ends by naming the files nobody read. A review that says "I did not look in here" is worth more than one
that lets you assume it did.

It also knows when to go home. Every pass has a budget and one round. No "just one more look" at three in the
morning.

## What it won't do

It will not prove your code correct. It will not notice a crime that none of the investigators was sent to look
for. Its rules are written in English and carried out by a language model, which is a bit like leaving
instructions for a very bright, very quick house guest: most of it happens, and you should still check the
stove. And it does not make decisions that are yours. Releases, security boundaries and anything that can't be
undone wait for you.

Court is in session whenever you are.

---

*Read next:* [Executive summary](executive-summary.md) · [User guide](userguide.md) · [Architecture](architecture.md) ·
[All the prompts, and the order to run them](../README.md)
