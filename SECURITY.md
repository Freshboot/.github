# Security Policy

Freshboot runs whole machines on your server and opens files you may not trust inside them. Its most important job is to keep those machines walled off. Thank you for helping keep it safe.

## Reporting a vulnerability

Please do not open a public issue or pull request for a security problem.

Report it privately with Report a vulnerability on the Security tab of the repo the problem is in. If you are not sure which repo, use https://github.com/Freshboot/Freshboot/security/advisories/new. Only you and the maintainer can see the report. You can also email mail@freshboot.site.

Please include:

- What is affected (server, host program, helper, command line tool, Docker image, GitHub Action) and the version you tested
- Steps to reproduce, ideally a short proof of concept
- What an attacker gains, and what access they need first

## What happens next

| Step | Target |
| --- | --- |
| First reply | 3 days |
| Confirmed or declined, with a severity score | 7 days |
| Fix released for critical and high | 30 days |
| Fix released for medium and low | 60 days |
| Advisory published | When the fixed version is out |
| Latest you may go public | 90 days after the report, unless we agree on another date |

These are targets for a very small team. If we are going to miss one, we tell you in the advisory. We ask GitHub for a CVE for every confirmed problem and publish the advisory once users can update. Please keep the details private until then.

## Scope

The most serious kind of problem is a machine getting out. That means anything running inside a machine that reaches the server, the host, a private network or another machine when an admin has not allowed it, or that leaves something behind for the next machine.

In scope:

- The server and web app: sign in, roles, API keys, share links and stored results
- The host program, `freshboot-host`, and how it runs machines and their network
- The helper that runs inside machines, and how everything it sends is read
- The command line tool, `freshboot`
- The Docker image, the release files and the workflows that build them
- The GitHub Action

Out of scope:

- An app harming the machine it was opened in. Machines are made to be thrown away
- A machine reaching the public internet when internet is turned on for it
- An address an admin chose to allow
- Holes in QEMU, KVM, Windows, Linux or Android themselves. Report those to their own projects. If Freshboot uses them in an unsafe way or ships a version with a known hole, that is in scope
- Attacks that need admin rights in Freshboot or root on the server first
- Flooding a server with traffic, spam, and social engineering of maintainers or users
- Scanner or AI tool output that has not been checked by hand
- Problems only in releases older than the latest one

## Supported versions

There is no release yet. Until there is one, test the newest commit on `main`. After that, only the latest release gets security fixes.

## Safe harbor

If you act in good faith under this policy, we will not take legal action against you or report you to anyone for your research. Good faith means you:

- Only test against your own servers and accounts
- Stop as soon as you can show the problem, and do not read, change or delete other people's data
- Give us a fair chance to fix the problem before you share details

If something you want to try is not clearly covered, ask in the advisory first.

## Credit

You are credited in the GitHub advisory unless you ask not to be. Tell us in the report if you want a different name or link.

Freshboot is free and has no paid bug bounty.
