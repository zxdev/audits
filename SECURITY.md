# Security policy

This repo is a set of Markdown prompts, agent definitions and manuals. It has no program to install, but an AI
agent that follows it runs commands on your machine, so a harmful instruction is a security problem.

## What to report

- An instruction or command here that could destroy data, leak secrets, or act outside the repo being audited.
- A way for the content of an audited repo to steer an agent through these prompts into doing something harmful.
- A private name, credential or other detail that should not be in this repo.

A mistake with no security effect, such as a wrong command or a broken link, is an ordinary
[issue](https://github.com/zxdev/audits/issues).

## How to report

Report it privately: open the repo's **Security** tab on GitHub and choose **Report a vulnerability**. Please do not
open a public issue. Say which file and line, what happens, and how to reproduce it.

Fixes are made on `main` only; there are no maintained older versions.

A vulnerability that these prompts helped you find in *another* project should go to that project, not here.
