# Architecture

## The core design decision: compute is deterministic, AI only narrates

Most "AI astrology" products pipe a birth date into an LLM and hope. Ming Astra deliberately does not. The system is split into two layers with a hard boundary:

| Layer | What it does | Technology | Why |
|---|---|---|---|
| **Compute engines** | Natal charts, planetary transits, BaZi pillars, I Ching hexagrams, lunar-almanac day officers | Pure JavaScript: Meeus astronomical algorithms + `astronomy-engine` (MIT) + calendrical math | Deterministic → unit-testable against published references, reproducible, free |
| **Narration** | Turns computed facts into plain-language daily guidance in the user's language | Gemini (`gemini-2.5-flash-lite`) via the backend | LLMs are good at prose, bad at ephemerides |

The LLM **never sees a raw birth date and "figures it out"** — it receives a structured fact sheet the engines computed and writes prose around it. Consequences:

- **Testability.** The engine layer has 55 regression anchors validated against external references (黃曆 almanac tables, Cafe Astrology ephemerides, Meeus worked examples). CI blocks any deploy that breaks a verified fact.
- **Cost control.** Facts are deterministic per (user, day), so narration is cacheable per (user, day, language). One LLM call serves every revisit that day; the flash-lite tier keeps the unit cost in fractions of a cent.
- **Honesty.** The product's marketing line — "computed, not guessed" — is an architectural property, not copy.

## Frontend

- **React 18 + Vite SPA.** No framework beyond React itself; vanilla CSS design system (glassmorphism dark-cosmic theme) with CSS variables — no Tailwind, no CSS-in-JS, no CSS modules.
- **The engines ship in the bundle.** Daily draws are computed client-side, instantly, offline-capable — the backend is only needed for AI narration, auth, and account state. This is unusual and deliberate: it removes a network round-trip from the core product moment and cuts server cost to near zero for free users.
- **GDPR by construction, not by banner.** Zero third-party requests: React is bundled (no CDN), fonts are self-hosted `woff2` (no Google Fonts tracking), analytics and AI features load only after explicit consent. The cookie banner's "reject" path genuinely runs nothing non-essential.
- **i18n as a first-class artifact.** English, German, Traditional Chinese — 619 keys per language, hand-maintained, with a CI parity check that fails the build if any language falls behind (missing keys would otherwise silently fall back to English in production).
- **Source layout:**

```
src/
  main.jsx          # entry: imports everything in dependency order
  app/              # application shell, state, routing
  ui/               # components, views, systems, legal
  engines/          # fate-engine (BaZi/I-Ching/almanac) + astro-engine (transits)
  content/          # data models, tarot deck (hand-authored SVG), meaning libraries
  services/         # backend API client, share-card generator
  i18n/             # translation dictionaries
  styles/           # global stylesheet
```

- **A migration story worth telling:** the app began as a legacy in-browser-Babel prototype (script tags, `window` globals). It was migrated to Vite *without rewriting the component code* — a small `react-globals.js` bridge re-exposes bundled React onto `window`, and the entry module reproduces the original script load order as side-effect imports. Ship the build-system win now; modernize modules incrementally. (Details in [decision record #1](04-engineering-decisions.md).)

## Backend

- **Node/Express on Google Cloud Run** (europe-west3), deployed from source (`gcloud run deploy --source`), scale-to-zero.
- **Two-cache design:**
  - a **draw cache** — deterministic computed draws keyed by (birth-params, date). Idempotent; a backstop for direct API callers since browsers compute locally.
  - an **AI narration cache** — Gemini narrations keyed by (facts-hash, language). This is the cost firewall: a cache hit costs zero LLM tokens.
- **The API is browser-public but layered:** per-IP rate limiting on all compute endpoints, optional JWT auth resolving a server-authoritative user tier, and a **calendar access horizon** per tier — free users can read N days ahead, premium more. The horizon is enforced server-side even though free draws are computed client-side: it exists primarily as an **anti-scraping backstop** so nobody can bulk-harvest the computed dataset via the raw API.
- **Auth:** Google Identity Services → ID-token verification server-side → short-lived session JWT. No passwords stored, ever.
- **Database:** MySQL over TLS through a connection pool, reachable **only** from the API's static egress IP (see [security](03-security.md)).
- **Ops console:** a standalone admin page (separate from the main bundle, unlinked, `noindex`; path withheld here) for user/tier administration — gated by Google sign-in against an owner allowlist, with infrastructure endpoints on a separate, stricter token-only guard.

## What runs where

```mermaid
sequenceDiagram
    participant B as Browser (SPA)
    participant S as Static host
    participant A as API (Cloud Run)
    participant G as Gemini
    participant D as MySQL

    B->>S: load app (bundled engines)
    Note over B: compute today's draw locally<br/>(deterministic, instant, free)
    B->>A: POST /synthesis (computed facts + JWT)
    A->>A: rate limit · tier check · horizon check
    A->>D: narration-cache lookup
    alt cache miss
        A->>G: narrate(facts, language)
        A->>D: store narration
    end
    A-->>B: daily reading
```
