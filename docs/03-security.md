# Security Design

A solo project is where security discipline is most tempting to skip — nobody reviews your shortcuts. The stance here was the opposite: every rule below is enforced by tooling or architecture, not by memory. Identifiers in this document are redacted; the *decisions* are the content.

## 1. No secrets in git — as an invariant, not a habit

- All runtime secrets (DB password, admin token, LLM API key, JWT signing key) live in **Google Secret Manager** and are injected into Cloud Run via `--set-secrets` at deploy time. Non-secret config (hostnames, model names, an owner-email allowlist) travels as plain env vars — the line between the two is explicit.
- `.env` files and copied build inputs are gitignored **and** `.dockerignore`d — a secret must not reach the container image either.
- Secret-access IAM is granted **per secret**, not project-wide: a new secret gets no access until deliberately bound. More friction, smaller blast radius.
- One committed throwaway credential existed briefly (a pre-launch Basic-Auth password-file for the coming-soon gate). It was treated as an incident: removed at launch, and the policy hardened to "no committed credential, even a throwaway."

## 2. No service-account key files — impersonation instead

The classic GCP failure mode is a downloaded `service-account.json` that ends up in a repo, a laptop backup, or a paste. Here, **no SA key file exists at all**:

- The human account holds only `roles/iam.serviceAccountTokenCreator` on the deploy/runtime service account and operates through **impersonation** (`gcloud config set auth/impersonate_service_account …`).
- Every deploy and audit-log entry shows the service account as the actor; the human credential is merely the base that mints **short-lived** tokens. Nothing long-lived exists to leak.
- Known remaining debt, documented rather than hidden: the SA still carries a broad legacy `roles/editor`; a least-privilege split (deployer SA vs. runtime SA) is on the hardening backlog.

## 3. Network: the database trusts one IP, period

Cloud Run egress normally comes from anonymous shared IP pools — useless for DB allowlisting. The fix:

```
Cloud Run → VPC connector → Cloud NAT → one reserved static IP → MySQL
```

- The MySQL server's remote-access list contains **exactly one IP** (the NAT's reserved address). The `%` wildcard was removed and verified live.
- Private Google Access keeps Secret Manager reachable while *all* egress routes through the NAT.
- The DB connection itself is TLS, certificate-verified, over a connection pool.
- A rollback path is pre-documented (re-adding the wildcard in the DB panel) — because a lockout during infra changes shouldn't require improvising at 2 a.m.
- Cost-aware: the NAT + reserved IP add only a few USD/month — security upgrades were chosen with the unit economics of a bootstrapped product in mind.

## 4. API endpoints: fail closed, and two grades of "admin"

- Diagnostic/migration endpoints require an admin-token header and **fail closed**: if the expected token is *unset* in the environment, the guard returns 503 rather than quietly allowing access. Misconfiguration degrades to "locked," never to "open."
- There are deliberately **two admin tiers**:
  - **Ops admin** (user/tier management): accepts the token *or* a Google-verified session whose email is on an owner allowlist — convenient for a browser console.
  - **Infra admin** (migrations, DB probes, cache clears): **token only.** A browser session, even the owner's, can never reach infrastructure operations. Verified by test: an allowlisted session gets 401 on infra routes.
- Public compute endpoints are per-IP rate-limited, and a per-tier **calendar access horizon** is enforced server-side as an anti-scraping backstop (see [architecture](01-architecture.md)).

## 5. The static host serves the app — and nothing else

Defense-in-depth on the web root, shipped inside every deploy artifact (see [CI/CD](02-cicd-pipeline.md) for why it must travel with the artifact):

- **Strict Content-Security-Policy** and hardening response headers.
- **Deny rules by extension and path**: markdown, JSX/TS source, sourcemaps, YAML, lockfiles, env files, and the internal `docs/` tree all return 404 even if a stray file ever reached the web root. Verifiable from outside right now: [`/CLAUDE.md`](https://mingastra.com/CLAUDE.md), `/src/main.jsx`, `/docs/` → 404.
- Auth for the pre-launch gate was implemented in the repo-shipped config, not the hosting panel — panel-written config is clobbered by the next git deploy (learned in production; written into the [decision records](04-engineering-decisions.md)).

## 6. Privacy (GDPR) as an architectural property

- **Zero third-party requests** from the frontend: bundled React (no CDN), self-hosted fonts (no Google Fonts beacon), no analytics before consent, LLM features load only after opt-in.
- Google sign-in means **no password storage at all**; sessions are short-lived signed JWTs.
- Backend request logging retention deliberately reduced to 7 days, matching the documented processing-activity record (ROPA) — data protection paperwork and infrastructure config kept consistent with each other.
- User deletion cascades through dependent records (account → birth parameters), implemented server-side.

## Threat model, honestly stated

This is a small commercial product, not a bank. The realistic adversaries are: **content scrapers** (→ rate limits + access horizon), **secret leakage via repo or image** (→ the invariants above), **opportunistic vuln scanning** (→ CSP, deny rules, fail-closed guards, Dependabot), and **my own future mistakes** (→ tooling-enforced rules, pre-documented rollbacks, decision records). Defenses were sized to that model — and the residual risks are written down, not wished away.
