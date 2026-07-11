# The AI-Agentic Development Workflow

Ming Astra was built by one person in three weeks (167 commits) using AI coding agents — primarily Claude Code — as the implementation workforce. This document is about the part that actually matters: **the engineering discipline that makes agentic output shippable.** Anyone can generate code with an agent; the craft is in the system around it.

## The project constitution: a machine-readable CLAUDE.md

The repo root carries a `CLAUDE.md` — a living document every agent session loads before touching code. It is not documentation *about* the project; it is **standing orders**, and it encodes three kinds of knowledge:

1. **Non-negotiable rules.** Examples from the real file:
   - *Diagnosis before execution* — for any bug, the agent must present root cause, evidence, impact, and proposed fixes, then **wait for approval** before changing code. This single rule prevents the classic agentic failure mode: confidently "fixing" the wrong thing.
   - *No secrets in git* — checked before every commit, no exceptions.
   - *Surgical edits only* — no opportunistic "cleanup" of code the task didn't touch; diffs stay reviewable.
   - *Fail loud* — "done" is a lie if anything was skipped silently; skipped tests must be reported as skipped.
2. **Institutional memory.** Every production lesson is written back into the constitution — the wrong-docroot 401 story, the panel-config clobbering trap, the `.env` quoting gotcha that corrupted a secret. An agent starting a session next month inherits everything this project has ever learned the hard way. Prose lessons become permanent guardrails.
3. **Product principles.** e.g. *design for the uninitiated user*: every esoteric symbol (a BaZi glyph like 癸) must ship with its decoded meaning (Yin Water) — a rule the agent applies to every UI it generates, keeping five arcane divination systems accessible to complete beginners.

Two agents (Claude and a second-opinion Gemini setup) share the same constitution; a **pre-commit hook fails any commit where the two mirror files diverge** — even the meta-layer is enforced by tooling, not by intention.

## Custom skills: encoding operations as executable knowledge

Beyond the constitution, the repo defines **agent skills** — scoped, versioned playbooks the agent invokes for known-dangerous operations:

| Skill | What it encodes |
|---|---|
| `verify-engines` | Run the regression harness + i18n parity check; how to *interpret* each failure class. Mandatory after any engine or translation change. |
| `deploy-backend` | The Cloud Run deploy path with every known gotcha: impersonation setup, per-secret IAM bindings, the `.env` quoting trap, "run root tests first — never ship a broken engine copy." |
| `sync-roadmap` | Keeps the human-readable progress tracker in sync with the monthly plan documents. |

The principle: **anything you'd write in a runbook for a human operator, write as a skill for the agent** — same knowledge, now executable and version-controlled.

## The trust boundary: regression tests, not vibes

The central question of agentic development is: *how do you trust code you didn't type?* The answer here is mechanical, and it's the same answer that works for human teams:

- **55 engine anchors validated against external ground truth** — published almanac tables (黃曆), Cafe Astrology ephemerides, Meeus worked examples. Not "the code agrees with itself"; the code agrees with *the world*.
- **619-key × 3-language i18n parity check** — an agent adding a feature in English cannot forget German and Chinese; the build fails.
- **Both run as a CI deploy gate.** An agent (or a human) can be wrong locally; production is protected structurally.
- **Live verification after every deploy** — HTTP 200 on the product, 404 probes on the source-deny rules. "CI is green" is a claim; production responding correctly is a fact.

The workflow in one sentence: **agents propose and implement; deterministic harnesses and a human product owner decide.**

## Process cadence

- **Monthly improvement plans** (versioned markdown in the repo) hold the backlog, completed items, blockers, and architecture decisions — so both humans and agent sessions share one source of truth for "what matters now."
- **Commit discipline:** agents present every diff for approval before committing; pushes to `main` (= production deploys) are exclusively a human decision.
- **Everything is written down.** The infra runbook exists in English and Traditional Chinese; decisions get ADRs; failures get lessons. Partly good practice — partly because in agentic development, *documentation is executable*: whatever is written well becomes something the next agent session does correctly by default.

## An honest assessment

What agentic development actually changed: **throughput, not standards.** The three-week timeline covers five computation engines, a trilingual UI, cloud infrastructure with proper secret handling, CI/CD, GDPR compliance work, and a commercial tiering system — a scope that would conventionally take one developer several months. What it did *not* change: someone still had to know what good architecture looks like, insist on diagnosis before fixes, refuse to ship without regression coverage, and understand every line well enough to own it in production. The agents multiplied execution; the engineering judgment — and the accountability — stayed human.
