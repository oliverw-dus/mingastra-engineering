# CI/CD Pipeline

**The real workflow file is in this repo: [`pipeline/deploy.yml`](../pipeline/deploy.yml)** — it is the workflow running in the private product repo today, unmodified except for this note. Push to `main` → live in production in roughly 15 seconds after the build.

## The constraint that shaped the design

The static frontend is hosted on a budget shared host (Hostinger, LiteSpeed). Its git auto-deploy integration can do exactly one thing: **copy files from a branch into the web root.** It cannot run `npm run build`. But a Vite app *requires* a build step — pushing raw source would serve uncompiled JSX and render a blank page.

So the naive setup (host pulls `main`) is impossible, and the question became: where does the build happen, and how does the artifact reach the host?

## Options considered — including the one that failed in practice

| Option | Outcome |
|---|---|
| **FTP upload from CI** | **Tried first, abandoned.** The host's FTP control socket timed out from GitHub Actions runners (`Timeout (control socket)`) — flaky infrastructure you don't control is not a deploy path. |
| **Commit `dist/` to `main`** | Rejected. Build artifacts in source history bloat the repo forever, guarantee merge conflicts, and would have required a web-root reconfiguration anyway. |
| **Dedicated `deploy` branch** (chosen) | CI builds `dist/` and force-publishes it as an **orphan single-commit branch**. The host's git integration points at `deploy` and just copies — which is the one thing it does well. |

The chosen design keeps a clean separation: `main` = source of truth, `deploy` = disposable compiled artifact. `force_orphan: true` keeps the artifact branch at exactly one commit — no history bloat, and nothing to leak.

## The pipeline, step by step

```mermaid
flowchart LR
    P["push to main"] --> T["npm test<br/>(engine anchors + i18n parity)"]
    T -->|red = deploy blocked| X["deploy blocked"]
    T --> A["npm audit<br/>(advisory only)"]
    A --> B["vite build → dist/"]
    B --> H["copy security .htaccess into dist/"]
    H --> D["publish dist/ → deploy branch<br/>(orphan, single commit)"]
    D --> W["host auto-pulls deploy<br/>→ live in ~15 s"]
```

Design choices an experienced reviewer should notice:

- **Tests are a deploy gate, not a formality.** The engine regression harness locks 55 externally-validated anchors (astronomical positions, almanac day-officers, hexagram mappings verified against published references). An engine "fix" that silently changes a verified fact **cannot reach production.** The i18n parity check does the same for translations — a missing German key fails the build instead of silently falling back to English for paying users.
- **`npm audit` is advisory (`|| true`), by explicit decision.** A new upstream CVE should surface in the log, not freeze all deploys; Dependabot opens the actual fix PRs. Blocking deploys on third-party disclosure timing is a denial-of-service against yourself.
- **The security `.htaccess` ships inside the artifact.** The host's git deploy *owns* the web root and clobbers anything not in the branch — so server config (CSP headers, source-file deny rules) must travel with every artifact, as its own permanent pipeline step. This was learned the hard way: config applied via the hosting panel was silently wiped by the next deploy.
- **`concurrency` with `cancel-in-progress`** — rapid consecutive pushes can't race each other into the web root.
- **The backend deploys separately** (Cloud Run, from-source builds) — static frontend and API have different risk profiles, rollback stories, and cadences; coupling them into one pipeline would make both worse.

## Verification discipline

Every deploy is verified live, not assumed: the site must return 200, and the source-deny rules are probed from outside (internal docs and raw source paths must 404). The deploy is done when production says it's done — not when CI turns green.
