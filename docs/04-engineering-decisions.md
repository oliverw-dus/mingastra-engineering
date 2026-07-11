# Engineering Decision Records

Eight decisions that shaped the system — recorded ADR-style: context, options, decision, consequences. Three of them exist because something **failed first**. Those are kept deliberately: a decision log that only contains wins is marketing, not engineering.

---

## ADR-1 · Migrate a browser-Babel prototype to Vite without a rewrite

**Context.** The first working product was a prototype: script tags, in-browser Babel, React from a CDN, components communicating via `window` globals. It worked, had paying-user-grade UI polish — and was unshippable (seconds of client-side JSX compilation; GDPR problem: CDN requests).

**Options.** (a) Full modernization — proper ES modules, imports, componentized rewrite. (b) A minimal bridge: keep the global-style code untouched, add a build system around it.

**Decision.** (b). A ~20-line `react-globals.js` puts bundled React back onto `window`; the Vite entry module replays the original script-tag order as side-effect imports. Every component file compiled unchanged.

**Consequences.** Build-time JSX, bundled dependencies and GDPR compliance landed in one afternoon with zero regression risk. The cost — a non-idiomatic module graph — is contained in one entry file and can be modernized incrementally. **Lesson: sequence migrations by risk, not by aesthetics.**

---

## ADR-2 · The deploy-branch pattern (born from an FTP failure)

**Context.** The static host can only *copy* a git branch into the web root; a Vite app needs a build step. First attempt: build in CI, push files over FTP.

**What failed.** The host's FTP control socket timed out from CI runners — intermittently, which is worse than always. A deploy path that fails intermittently trains you to re-run pipelines instead of trusting them.

**Decision.** CI publishes compiled `dist/` to an orphan single-commit `deploy` branch; the host's git integration (its one reliable mechanism) copies that. Full detail in [CI/CD](02-cicd-pipeline.md).

**Consequences.** Deploys became boring — push, ~15 s, live. **Lesson: build on the host's strongest primitive, not its most convenient-looking one.**

---

## ADR-3 · The wrong document root — hours of 401s from one path

**Context.** A pre-launch HTTP Basic-Auth gate needed an `AuthUserFile` with an absolute server path. The domain was configured as an *addon* domain — its real web root lives under `domains/<domain>/public_html/`, not the account's top-level `public_html/` (which is a different site entirely).

**What failed.** The auth file pointed at the wrong root. LiteSpeed fails this **silently**: it can't read the credentials file, so it rejects *all* logins with 401 — indistinguishable from "wrong password." Hours went into rotating credentials that were never the problem.

**Decision & fix.** Verify ground truth before configuring against it: a one-line PHP probe (`<?php echo __DIR__;`) printed the real docroot in seconds. The path was corrected; the probe technique went into the runbook.

**Consequences / lesson.** **When a system fails silently, stop varying inputs and start verifying assumptions.** The cheapest debugging tool is the one that prints reality.

---

## ADR-4 · Panel-managed server config is a trap on git-deployed hosts

**Context.** The hosting panel offers "Password Protect Directories" — it writes into the web root's `.htaccess`.

**What failed.** The git auto-deploy *owns* the web root: the next push clobbered the panel-written config, silently removing the protection.

**Decision.** All server config that must survive (CSP headers, source-deny rules, the then-active auth gate) lives in the repo and ships inside every artifact as a dedicated pipeline step — one that is deliberately separate from temporary steps, so removing the launch gate could never accidentally drop the permanent security headers.

**Consequences / lesson.** **Exactly one system may own a directory.** Everything that must persist must flow through the owner.

---

## ADR-5 · Service-account impersonation, no key files

**Context.** Cloud deploys need credentials. The default path — download a `service-account.json` — creates a long-lived secret that must never touch the repo (a standing violation risk forever).

**Decision.** No key files exist. The human account mints short-lived tokens via `roles/iam.serviceAccountTokenCreator` and impersonates the service account for every operation. Audit logs show the SA as actor; nothing long-lived can leak.

**Consequences.** Slightly more setup, zero standing secrets, and honest audit trails. Documented residual debt: the SA's broad legacy role awaits a least-privilege split. **Lesson: prefer credentials that expire over credentials you must protect.**

---

## ADR-6 · Deterministic engines compute; the LLM only narrates

**Context.** The product promises daily readings from five divination systems. The obvious 2026 shortcut: prompt an LLM with the birth data and ship whatever comes back.

**Decision.** Hard split (detailed in [architecture](01-architecture.md)): pure-JS engines compute all facts; the LLM renders prose from a computed fact sheet. The engines are locked by 55 regression anchors validated against external references, enforced as a CI deploy gate.

**Consequences.** Readings are reproducible and testable; narration is cacheable per (facts, language), collapsing LLM cost; the "computed, not guessed" positioning is architecturally true. Cost: the engines were *much* harder to build than a prompt. **Lesson: put the LLM where language lives, not where correctness lives.**

---

## ADR-7 · A boundary bug worth respecting: solar terms and the almanac

**Context.** The Chinese almanac's day-officer (建除) cycle resets relative to solar-term month boundaries. Approximating those boundaries with a fixed lookup table produced subtly wrong officers on days near a term — the worst kind of bug for a credibility product: wrong only sometimes, and only where a domain expert would look.

**Decision.** Replace the approximation with a proper astronomical solution: a pure-JS solar-term solver implementing Meeus solar-longitude algorithms, plus the correct boundary-day rule, validated day-by-day against published 黃曆 almanac tables — then frozen into the regression harness so the fix can never silently regress.

**Consequences / lesson.** **In domains with a written ground truth, validate against the ground truth — not against your own implementation's consistency.** Approximations near boundaries are where credibility dies.

---

## ADR-8 · Client-side compute with a server-side fence

**Context.** Draws are computed in the browser (instant UX, zero server cost — ADR-6 made them deterministic and bundleable). But the same computability makes the full calendar dataset scrapable, and the business model tiers access by calendar horizon.

**Decision.** Tiering is **server-authoritative** (the user's tier lives in the database, resolved per request), and the API enforces the per-tier horizon even for endpoints browsers rarely call — a deliberate anti-scraping backstop rather than the primary UX gate. Client and server agree on the rules; only the server is believed.

**Consequences.** Free-tier UX stays instant and offline-capable; bulk harvesting through the raw API hits rate limits and horizon guards. **Lesson: you may compute on the client, but never *decide* on the client.**
