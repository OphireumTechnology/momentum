<div align="center">

<img src="docs/assets/momentum-animated-hero.svg" width="100%" alt="Momentum Transportation and Hauling — animated freight routes and fleet technology banner" />

# MOMENTUM TRANSPORTATION & HAULING LLC
**Moving Business Forward.**

**Commercial transportation · Freight logistics · Heavy hauling · South Carolina and Southeast regional corridors**

[![Website](https://img.shields.io/badge/Website-momentumtransporthauling.com-C99A31?style=for-the-badge)](https://momentumtransporthauling.com)
[![React](https://img.shields.io/badge/React-19-071E41?style=flat-square&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-7-071E41?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-071E41?style=flat-square&logo=vite)](https://vite.dev/)
[![Node](https://img.shields.io/badge/Node-22-071E41?style=flat-square&logo=nodedotjs)](https://nodejs.org/)

[Explore the Website](https://momentumtransporthauling.com) · [Request a Quote](https://momentumtransporthauling.com) · [Architecture](#platform-architecture) · [Visual Process Flows](#visual-process-flows) · [Developer Setup](#developer-quickstart) · [Operational Readiness](#release--operational-readiness)

</div>

> **Engineering status (source-reviewed 2026-12-29):** This document describes capabilities implemented or represented in the `main` source tree at commit `c5e4f67ae33c76f0b5109a11526ce7c784fcfeaf`. Source availability is **not** proof of successful live deployment or third-party delivery. In particular, end-to-end delivery of quote notifications to both official inboxes has **not** been independently established. Documentation updates describe, but do not alter, application logic.

## Platform at a glance

Momentum is a customer-facing transportation and hauling website backed by a TypeScript/Express service. It showcases commercial hauling operations, fleet and equipment, safety, services and corridors; provides an interactive estimate experience; collects structured quote requests, general contact messages and driver applications; and includes an optional server-side AI quote-assistance endpoint.

<img src="docs/assets/momentum-corridors.svg" width="100%" alt="Animated schematic of Columbia-based I-77, I-26 and I-20 freight corridors (not to scale)" />

### Customer website: implemented page modules

| Page module | Primary capability | Source |
| --- | --- | --- |
| Home | Corporate introduction, service filters, corridor information and illustrative corridor estimator | `src/components/pages/HomePage.tsx` |
| About | Company information and identity | `src/components/pages/AboutPage.tsx` |
| Services | Freight transportation, commercial hauling, regional corridors, cargo van delivery and construction hauling | `src/components/pages/ServicesPage.tsx` |
| Fleet | Fleet/equipment presentation | `src/components/pages/FleetPage.tsx` |
| Service Areas | Regional service coverage and corridors | `src/components/pages/ServiceAreasPage.tsx` |
| Request a Quote | Structured quote intake, validation, service-specific fields, submission reference and delivery-state presentation | `src/components/pages/QuotePage.tsx` |
| Contact | General inquiries submitted to the API | `src/components/pages/ContactPage.tsx` |
| Careers | Driver application form submitted to the API | `src/components/pages/CareersPage.tsx` |
| Safety | Safety-focused business information | `src/components/pages/SafetyPage.tsx` |
| Company Profile | Company profile and related collateral | `src/components/pages/CompanyProfilePage.tsx` |

> The website uses application-controlled navigation in `src/App.tsx`; these are **page modules**, not necessarily independently registered React Router URL routes.

### Service categories represented in quote intake

- Dry van commercial freight and dedicated/regional lanes.
- Flatbed, step-deck and construction material delivery.
- Cargo van and expedited delivery.
- Heavy hauling, equipment mobilization and construction project logistics.
- Special handling, loading requirements, pickup/delivery dates, estimated weight and cargo details.

The shared set of categories and normalization rules lives in `src/shared/quoteSchema.ts`. Shipment pricing, permits, capacity and acceptance require human operations review; an illustrative estimate is **not** a binding freight quotation.

## Visual process flows

The following process illustrations map the website's customer experience and engineering workflows. Moving vector paths show the direction of information and control; they are explanatory diagrams, not live telemetry.

### Customer experience

<img src="docs/assets/momentum-customer-journey.svg" width="100%" alt="Customer journey: discover services, use the illustrative corridor estimator, submit a structured quote and retain a reference for human operations review" />

The corridor estimator uses predefined values and service multipliers. It is not live route optimization. A visitor can proceed to the quote form; the estimate is not binding.

### Quote engine: intake, validation and persistence

<img src="docs/assets/momentum-quote-processing.svg" width="100%" alt="Quote intake flow: shared schema validation, Express validation and idempotency, configured Supabase RPC, quote reference and separate notification rows" />

With Supabase configured, the RPC is intended to create the quote and notification rows in one operation. Local fallback mode has different persistence and operational assumptions.

### Advisory AI decision flow

<img src="docs/assets/momentum-ai-assist.svg" width="100%" alt="Quote-assist API branches to configured Gemini or a rule-based fallback, returning an advisory estimate requiring human operations review" />

The AI endpoint is optional; its existence does not imply autonomous dispatch, live vehicle tracking or a guaranteed freight rate.

### Notification reliability and recovery

<img src="docs/assets/momentum-notification-flow.svg" width="100%" alt="Outbox worker claims pending rows and sends separate operations and general inbox notifications via Resend; failures have retry or terminal states, and final receipt needs separate verification" />

The two recipient records must be verified individually. Provider acceptance, retry handling and actual inbox receipt are distinct stages.

### Contact and careers intake

<img src="docs/assets/momentum-contact-careers.svg" width="100%" alt="Contact and careers forms submit to their separate Express API endpoints and use configured email handling via Resend or SMTP" />

Contact and careers submissions use configured email transport, not the same durable quote/outbox persistence path.

### Engineering and release quality gates

<img src="docs/assets/momentum-release-engineering.svg" width="100%" alt="Source control, CI checks, evidence review, GitHub Pages frontend, separate Railway backend and operational acceptance" />

Type checking, production build, quote regression and responsive/accessibility checks are release evidence; deployment health and notification receipt require independent acceptance. See [Testing and release workflow](#testing-and-release-workflow).

## Platform architecture

<img src="docs/assets/momentum-architecture.svg" width="100%" alt="Animated architecture showing React, Express, Supabase, Resend and optional Gemini assistance" />

```mermaid
flowchart LR
    C[Customer browser] --> W[React 19 + Vite 8 website]
    W -->|HTTPS API calls| A[Express + TypeScript API]
    A --> V[Validation, rate limits and controls]
    V --> Q[Quote persistence]
    Q --> S[(Supabase quotes and email_outbox)]
    S --> O[Durable outbox worker]
    O --> R[Resend email API]
    A -. Optional .-> G[Google Gemini quote assistant]
    A --> M[Contact and careers email handling]
    M --> R
    M -. SMTP alternative .-> SMTP[SMTP]
```

**Frontend.** React 19, TypeScript, Vite 8, Tailwind CSS 4, `lucide-react` and `motion`. Reusable header/footer, responsive tabs, image fallback handling and central brand/assets configuration.

**Backend.** Node.js/TypeScript with Express; input validation, endpoint-specific rate limiting, cross-origin controls and protected administrator reads. `server.ts` is the application entry point.

**Data and messaging.** Supabase REST/RPC integration for configured deployments, plus an application fallback persistence path when Supabase is not configured. The backend selects the appropriate outbox worker based on persistence mode. Resend is used for configured Supabase notification delivery; the local path supports configured Resend or SMTP. These modes have different operational assumptions.

**AI-assisted estimates.** An optional `/api/ai/quote-assist` route incorporates Google Gemini when configured. AI suggestions are advisory, not dispatch decisions, guaranteed route plans, or final quoted prices.

### Key source layout

```text
.
├── .github/workflows/       # Build, release and responsive checks
├── docs/
│   ├── assets/              # Animated, self-hosted SVG artwork
│   ├── ARCHITECTURE.md      # Design, integration and data flow
│   ├── DEVELOPMENT.md       # Setup, developer operations and tests
│   └── OPERATIONS.md        # Release acceptance and known blockers
├── public/                  # Brand imagery and public collateral
├── server/
│   ├── persistence.ts       # Quote storage abstractions
│   ├── emailOutbox.ts       # Email content and local dispatch
│   ├── supabaseEmailWorker.ts
│   └── supabaseRest.ts
├── src/
│   ├── components/common/
│   ├── components/pages/    # 10 website modules
│   ├── config/              # Company, API and asset configuration
│   └── shared/quoteSchema.ts
├── supabase/migrations/     # Alternate bootstrap and live-schema migrations
├── tests/                   # Quote delivery and responsive/a11y tests
├── server.ts
└── package.json
```

## API surface

| Method | Path | Intent | Access |
| --- | --- | --- | --- |
| GET | `/api/health` | Backend health response | Public |
| POST | `/api/quotes` | Validate and persist a new quote; initiate notifications | Public, rate-limited |
| POST | `/api/ai/quote-assist` | Optional advisory equipment/route estimation | Public, rate-limited |
| POST | `/api/contact` | Submit general inquiry | Public, rate-limited |
| POST | `/api/careers` | Submit driver application | Public, rate-limited |
| GET | `/api/quotes` | Read quote data | Administrator token required |
| GET | `/api/admin/quotes` | Administrator quote view | Administrator token required |
| GET | `/api/admin/outbox` | Administrator outbox view | Administrator token required |
| GET | `/api/version` | Application version metadata | Public |

Endpoint availability in source does not certify service uptime. Never put an administrator API token, Resend key or Supabase secret in browser code.

## Quote request and delivery lifecycle

```mermaid
sequenceDiagram
    participant U as Customer
    participant F as Quote form
    participant A as Express API
    participant D as Supabase RPC
    participant O as email_outbox worker
    participant E as Resend
    U->>F: Provide shipment details + consent
    F->>F: Validate and normalize
    F->>A: POST /api/quotes + idempotency key
    A->>D: submit_quote_request
    D-->>A: Quote reference and queue status
    A-->>F: Submission status
    O->>D: Claim pending rows
    O->>E: Send independently per recipient
    E-->>O: Provider acceptance / message ID
    O->>D: Record status or retry
```

The intended notification recipients are **wright.wendell@icloud.com** (operations) and **info@momentumtransporthauling.com** (general). Each must be separately represented, dispatched and verified. An outbox row marked `sent`, or a provider API response, does **not** alone prove final mailbox delivery. Confirm Resend delivery events and receipt in **both** official inboxes.

## Developer quickstart

**Requirements:** Node.js 22, npm, and access to any optional integrations you intend to test.

```bash
git clone https://github.com/OphireumTechnology/momentum.git
cd momentum
npm install --no-package-lock
cp .env.example .env
npm run dev
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if desired. The development command runs `tsx server.ts`, which integrates Vite. For a frontend production build run:

```bash
npm run lint
npm run build
node --import tsx --test tests/quote-dual-recipient.test.mjs
```

`npm run lint` currently executes TypeScript type checking (`tsc --noEmit`); it is not an ESLint rule set.

### Configuration

Start with the tracked `.env.example`; it contains **names only** and no secrets. Relevant configuration groups include:

| Purpose | Variables |
| --- | --- |
| Runtime / API | `VITE_API_BASE_URL`, `CORS_ALLOWED_ORIGINS`, `ADMIN_API_TOKEN` |
| Persistence | `SUPABASE_URL`, `SUPABASE_SECRET_KEY` or legacy `SUPABASE_SERVICE_ROLE_KEY` |
| Email delivery | `RESEND_API_KEY`, `EMAIL_FROM`, `QUOTE_NOTIFICATION_EMAILS` |
| SMTP fallback | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_SECURE` |
| Optional AI | `GEMINI_API_KEY` |
| Security / alerts | `IP_HASH_SALT`, `ALERT_WEBHOOK_URL` |

`VITE_*` values are browser-exposed at build time; **never** use that prefix for credentials. Production credentials belong in Railway/environment secret management. Add `.env` to no commits. Check `src/config/api.ts` for the existing static-hosting Railway API fallback before changing public routing.

## Testing and release workflow

The repository currently includes:

- `.github/workflows/quote-release-checks.yml`: Node 22 installation, TypeScript verification, Vite build, quote two-recipient regression test and source contract assertions.
- `.github/workflows/mobile-responsive-checks.yml`: responsive/accessibility browser checks.
- `.github/workflows/deploy.yml`: frontend deployment workflow.
- `tests/quote-dual-recipient.test.mjs`: quote notification and retry behavior test suite.
- `tests/responsive-a11y.spec.mjs`: responsive/accessibility tests.

Review current workflow run conclusions before reporting a pass; the presence of a workflow file is not evidence of a successful execution. Documentation-only changes do not grant release approval.

## Release & operational readiness

| Domain | Source evidence | Operational status |
| --- | --- | --- |
| Corporate site | Ten React page modules and brand configuration | Implemented in source; live audit not conducted here |
| Quote intake | Form + `POST /api/quotes` + shared schema | Implemented in source; production submission requires controlled verification |
| Persistence | Supabase RPC and fallback path | Implemented paths; deployment-specific schema/settings require verification |
| Two-recipient notices | Separate recipient logic and email outbox | **Not independently verified end to end** |
| AI quote assist | Optional `/api/ai/quote-assist` + Gemini integration | Conditional on provider configuration; advisory only |
| Admin reads | Protected GET endpoints | Backend token control; not a claim of a finished admin portal |
| CI and deployment | GitHub Actions workflows | Latest workflow results and deployed revision must be checked |

**Known release concern:** Draft PRs [#10](https://github.com/OphireumTechnology/momentum/pull/10), [#11](https://github.com/OphireumTechnology/momentum/pull/11), [#13](https://github.com/OphireumTechnology/momentum/pull/13) and [#14](https://github.com/OphireumTechnology/momentum/pull/14) contain diagnostic/worker improvements that are **not on the documented `main` commit**. Do not describe their changes as shipped. There are competing migration variants under `supabase/migrations`; do not run all migrations indiscriminately against an existing production database.

Release gates are detailed in [OPERATIONS.md](docs/OPERATIONS.md), with engineering context in [ARCHITECTURE.md](docs/ARCHITECTURE.md) and [DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Visual identity and accessibility

This repository documentation includes nine original, self-hosted SVG images: animated hero artwork, a conceptual corridor network, the system architecture and six coordinated process-flow illustrations. Each has alternative text, image titles and descriptions. Process-flow graphics use Momentum’s navy, gold and cyan treatment, differentiated paths, vector iconography and a static readable layout. The vector animation runs through SVG motion paths; in environments that restrict SVG animation or where reduced motion is requested, readers still see the static visual structure. GitHub may limit or sanitize advanced SVG animation depending on its renderer. These graphics describe the product; they are **not** proof of real-time fleet GPS, live routing or automated dispatch.

Brand tokens from `src/config/company.ts`: **deep navy `#071E41`**, **gold `#C99A31`**, ivory white and slate.

## Company contact

**Momentum Transportation & Hauling LLC**  
2 Penhurst Ct., Columbia, SC 29229, USA  
**Phone:** +1 (803) 718-5509  
**Operations:** [wright.wendell@icloud.com](mailto:wright.wendell@icloud.com)  
**General inquiries:** [info@momentumtransporthauling.com](mailto:info@momentumtransporthauling.com)  
**Website:** https://momentumtransporthauling.com

---

<div align="center">

**MOMENTUM TRANSPORTATION & HAULING LLC** · *Moving Business Forward.*

Documentation describes the present codebase; production acceptance remains a separate engineering and operational decision.

</div>
