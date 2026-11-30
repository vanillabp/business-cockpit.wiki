The code of the Business Cockpit is checked for security bugs by an automated audit. This page says
how that audit works, what it looked at and what it found, run by run. If you only want to know
where things stand, read the table in [The runs](#the-runs): it counts the confirmed findings of
each run and links the commits which fixed them.

Every confirmed finding of the last run is fixed on `main`. The fixes are part of every release from
Business Cockpit 1.0.0 on. The cockpit adapters needed no change. The page names no details of the
findings, and neither do the commits it links.

If you found a security problem yourself, please do not open an issue. Report it privately as the
[security policy](https://github.com/vanillabp/business-cockpit/security/policy) says.

1. [The runs](#the-runs)<br>
   One row per run, newest first, with the number of findings and the commits which fixed them.
1. [How the audit works](#how-the-audit-works)<br>
   The tool, the model and the six phases of a run.
1. [What the last run looked at](#what-the-last-run-looked-at)<br>
   The repository, the commit, the parts of the code and the number of agents.
1. [What the audit does not cover](#what-the-audit-does-not-cover)<br>
   What no run has checked so far, and why one run is not the end.
1. [How severe a finding is](#how-severe-a-finding-is)<br>
   The four levels, from critical to low.

## The runs

Each cell counts the confirmed findings of one level. Below the count are the commits which fixed
them, one commit per finding. A finding which is not fixed on purpose would show as "accepted", with
a link to the decision behind it. A finding which is not fixed yet would show as "open".

| Date | Commit | Critical | High | Medium | Low |
|---|---|---|---|---|---|
| 2026-11-23 | [f5a6099e](https://github.com/vanillabp/business-cockpit/tree/f5a6099e11c4e7d769507837f7a21c21555420ff) | 0 | 0 | 8, all fixed:<br>[e2df41d0](https://github.com/vanillabp/business-cockpit/commit/e2df41d06505c94bbc1517c5cf932870e1517dd8)<br>[137fc8e0](https://github.com/vanillabp/business-cockpit/commit/137fc8e04810790111ad5489f36b0ef16bbd243a)<br>[7c71f9b7](https://github.com/vanillabp/business-cockpit/commit/7c71f9b769c14e1f6452983efe61aba403bbbc19)<br>[677b6399](https://github.com/vanillabp/business-cockpit/commit/677b63997c9cb6b772119241f772bc68eb09def4)<br>[3c810b74](https://github.com/vanillabp/business-cockpit/commit/3c810b74725f8b4f2a1001461202f191dd6a8a87)<br>[8ac1b3b2](https://github.com/vanillabp/business-cockpit/commit/8ac1b3b2318586ee6748144d64690bff3af95999)<br>[f345e228](https://github.com/vanillabp/business-cockpit/commit/f345e228bcbeabb43d2a80358017fea968d652e4)<br>[3b484282](https://github.com/vanillabp/business-cockpit/commit/3b484282ea3451140353f9b6fa508f767ca7226c) | 4, all fixed:<br>[149d69c9](https://github.com/vanillabp/business-cockpit/commit/149d69c91430fcd85ecb0b9b8dd71ae0472e3c1a)<br>[3906c738](https://github.com/vanillabp/business-cockpit/commit/3906c7388d7430eb4846dea89a0374eb926edc42)<br>[e10448b5](https://github.com/vanillabp/business-cockpit/commit/e10448b5e737b9cb69b5006a325cea52fec03963)<br>[3d5a9e53](https://github.com/vanillabp/business-cockpit/commit/3d5a9e536b69b24445693325f7a19ae950c7e699) |

All commits are in the repository
[vanillabp/business-cockpit](https://github.com/vanillabp/business-cockpit). The run of 2026-11-23
also rejected 3 candidates, because the agents which checked them could disprove them. It also wrote
23 hardening notes. A hardening note is a place where a second line of defence would help, but no
attack gets through today. Hardening notes are not findings, so they are not in the table. They are
handled separately.

## How the audit works

The audit uses the skill `security-audit` from
[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), published by
Cloudflare under the MIT license. A skill is a set of instructions a coding agent follows. The
audit ran in Claude Code with the model Claude Fable 5.2, for the agent which led the run and for
every agent it started.

A run has six phases:

1. **Recon.** Agents map the application: its parts, where data comes in, and which side trusts
   which.
2. **Hunt.** Agents attack the code from different angles, one class of attack each, for example
   injection, access control, business logic or cryptography.
3. **Validate.** Other agents try to disprove each finding. A finding only survives if they cannot.
4. **Report.** The run writes a report for people, with the path through the code for each finding.
5. **Structured output.** The run writes the findings once more as a file a program can read and
   check.
6. **Verify.** Fresh agents check every claim of that file against the source code.

The agent which checks a finding is never the agent which found it. A finding needs a concrete
attack with real damage. A missing second line of defence alone is a hardening note, not a finding.

## What the last run looked at

The run of 2026-11-23 audited the repository
[vanillabp/business-cockpit](https://github.com/vanillabp/business-cockpit) at commit `f5a6099e`,
which was `main` at that time. It read the server code of the cockpit, the reference application
`container`, the libraries in `support` which the cockpit and the workflow modules share, the
platform-neutral part of the cockpit adapters in `extensions-commons`, and the API specifications
with their generated clients.

There was one run, with this many agents per phase:

| Phase | Agents |
|---|---|
| Recon | 3 |
| Hunt | 10 |
| Validate | 8 |
| Verify | 13 |

It confirmed 12 findings: none critical, none high, 8 medium and 4 low.

## What the audit does not cover

The audit reads the source code. It does not run against an installation. So no run so far has
used a browser, a MongoDB, a Kafka broker, an identity provider or a second cockpit node. Where a
finding needed it, the agents proved it with small test programs built from the real classes.

The dependencies were not checked against databases of known vulnerabilities. That is a separate
job, and tools for it exist. The user interfaces were not audited either. This repository holds no
browser code.

One run does not find everything. Each run follows different paths through the code. The authors
of the skill report that one run finds about half of what several runs find together. So the audit
is run again, and each run gets a row of its own in the table.

## How severe a finding is

The skill rates a finding by what an attacker can really do with it, not by a checklist:

| Level | What it means |
|---|---|
| Critical | Damage without any login: running code on the server, reading the whole database, or taking over an administrator account. |
| High | Running code or reading data after a login, stored script code which runs for all users, or getting past a login or a role check completely. |
| Medium | Script code which runs only under special conditions, a forged request which changes something that matters, leaked secrets, or getting past a rule with real but limited damage. |
| Low | Leaked data which is not secret, or a denial of service which needs a sustained effort. |
