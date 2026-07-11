# Ming Astra (命明) — Engineering Case Study

**Live product:** [mingastra.com](https://mingastra.com) · **Built solo in 3 weeks** (167 commits, 2026-06-19 → 2026-07-11) · **Production, GDPR-compliant, commercially tiered**

![React](https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Google Cloud Run](https://img.shields.io/badge/Cloud_Run-4285F4?logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?logo=googlegemini&logoColor=white)

Ming Astra unifies **five divination systems** — Western astrology, the I Ching, BaZi (八字) destiny charts, the Chinese lunar almanac, and tarot — into one AI-synthesised daily reading. Every reading is **computed, not guessed**: deterministic astronomical and calendrical engines produce the facts; an LLM only narrates them.

[![Ming Astra landing page](assets/landing.png)](https://mingastra.com)

> **Note on source code:** the product is closed-source (it is a commercial venture). This repository is the engineering case study — architecture, CI/CD, security design, decision records, and the AI-agentic development process — plus the real deployment pipeline code. Everything here describes a system you can verify running live at [mingastra.com](https://mingastra.com).

---

## For the 30-second read

| | |
|---|---|
| **What** | A commercial SaaS web product: computed multi-system daily divination readings, AI-narrated, freemium-tiered |
| **Role** | Solo: product concept, full-stack engineering, infrastructure, security, i18n, commercial strategy |
| **Frontend** | React 18 + Vite SPA, vanilla CSS design system, fully self-hosted assets (GDPR: zero third-party requests) |
| **Backend** | Node/Express on Google Cloud Run, MySQL, Google Secret Manager, static-egress VPC networking |
| **CI/CD** | GitHub Actions: regression-gated build → compiled artifact branch → auto-deploy to production in ~15 s |
| **AI (product)** | Gemini narrates deterministic engine output — cached, rate-limited, cost-engineered |
| **AI (process)** | Built with an agentic coding workflow (Claude Code) under explicit engineering guardrails — [read how](docs/05-ai-agentic-workflow.md) |
| **Quality gates** | 55 externally-validated engine regression anchors + 619-key × 3-language i18n parity check — a red test blocks deployment |
| **Languages** | English, German, Traditional Chinese — full parity, enforced by CI |

## For the 10-minute engineering read

The deep dives, in reading order:

1. **[Architecture](docs/01-architecture.md)** — the full-stack picture: deterministic compute engines vs. AI narration, the two-cache design, why the frontend computes locally but the API guards anyway.
2. **[CI/CD pipeline](docs/02-cicd-pipeline.md)** — shipping a build-step product through a copy-only host: the compiled-artifact-branch pattern, with the [real workflow file](pipeline/deploy.yml).
3. **[Security design](docs/03-security.md)** — no secrets in git (enforced), service-account impersonation instead of key files, per-secret IAM, static egress IP + DB allowlisting, fail-closed admin endpoints, strict CSP.
4. **[Engineering decision records](docs/04-engineering-decisions.md)** — eight ADR-style records **including the failures**: the FTP deploy that timed out and forced a better design, the wrong document root that cost hours of 401s, and what each mistake taught.
5. **[The AI-agentic workflow](docs/05-ai-agentic-workflow.md)** — how one person ships production software with AI agents without losing engineering discipline: machine-readable project constitutions, custom agent skills, regression harnesses as the trust boundary.

## Architecture at a glance

```mermaid
flowchart LR
    subgraph Client["Browser (SPA)"]
        FE["React 18 + Vite<br/>deterministic engines bundled<br/>(astronomy + calendrical math)"]
    end

    subgraph CI["GitHub Actions"]
        GA["test → audit → build<br/>publish dist/ to deploy branch"]
    end

    subgraph Static["Static host (LiteSpeed)"]
        WEB["mingastra.com<br/>strict CSP + source-deny rules"]
    end

    subgraph GCP["Google Cloud (europe-west3)"]
        API["Cloud Run: Node/Express<br/>rate-limited · tier-guarded"]
        SM["Secret Manager"]
        NAT["Cloud NAT<br/>static egress IP"]
    end

    DB[("MySQL<br/>IP-allowlisted")]
    LLM["Gemini API<br/>(narration only)"]

    Dev["git push (main)"] --> GA --> WEB
    FE -->|"HTTPS"| WEB
    FE -->|"/synthesis + auth"| API
    API --> SM
    API --> NAT --> DB
    API -->|"cache-first"| LLM
```

Key property: **the AI never computes fate logic.** Charts, transits, hexagrams and almanac data come from deterministic engines validated against published references (Meeus astronomical algorithms, 黃曆 almanac data, Cafe Astrology ephemerides). The LLM receives computed facts and writes prose — which makes output testable, cacheable, and cheap.

## Signals worth checking yourself

- **It's real and live:** [mingastra.com](https://mingastra.com) — sign-up, tiering, three languages, all functional.
- **Security posture is verifiable from outside:** try [mingastra.com/CLAUDE.md](https://mingastra.com/CLAUDE.md) or `/src/main.jsx` — 404 by design; inspect the CSP response headers.
- **The pipeline code is the real one:** [pipeline/deploy.yml](pipeline/deploy.yml) is the workflow running in the private repo today, sanitized only of identifiers.
- **The failure stories are in writing:** [decision records](docs/04-engineering-decisions.md) document what went wrong and why the current design exists. Engineers who only document successes haven't shipped much.

## Contact

**Oliver Wang** — [GitHub @oliverw-dus](https://github.com/oliverw-dus)

*This case study intentionally excludes: the fate-computation engines, interpretation content libraries, i18n dictionaries, backend business logic, database schema, and all infrastructure identifiers. That's the commercial core — the point of this repo is to show engineering judgment, including the judgment of what not to publish.*
