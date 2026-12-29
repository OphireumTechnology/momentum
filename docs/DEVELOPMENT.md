# Momentum Development Guide

> Applies to source baseline `main` commit `c5e4f67ae33c76f0b5109a11526ce7c784fcfeaf`, reviewed 2026-12-29.

## Local environment

Install Node.js 22 and npm. Clone the repository:

```bash
git clone https://github.com/OphireumTechnology/momentum.git
cd momentum
npm install --no-package-lock
cp .env.example .env
npm run dev
```

PowerShell: `Copy-Item .env.example .env`. `npm run dev` invokes `tsx server.ts` and serves the API together with Vite development middleware. Do not assume every external integration works without secrets or external services.

## Commands

| Command | Definition |
| --- | --- |
| `npm run dev` | `tsx server.ts` integrated development |
| `npm run start` | `tsx server.ts` application server |
| `npm run lint` | `tsc --noEmit` type checking |
| `npm run build` | `vite build` static frontend bundle |
| `npm run preview` | `vite preview` Vite build preview |
| `node --import tsx --test tests/quote-dual-recipient.test.mjs` | Quote notification regression suite |

The project tracks `bun.lock`, while CI currently uses `npm install --no-package-lock`; avoid changing package-manager conventions without reviewing lockfile reproducibility and CI together.

## Environment variable reference

See `.env.example`. Configure only the integrations you need, and keep secrets out of Git history:

- `SUPABASE_URL` and `SUPABASE_SECRET_KEY` or legacy `SUPABASE_SERVICE_ROLE_KEY` — server database access.
- `RESEND_API_KEY`, `EMAIL_FROM`, `QUOTE_NOTIFICATION_EMAILS` — outbound messages.
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` — fallback SMTP path.
- `GEMINI_API_KEY` — optional AI quote assistant.
- `CORS_ALLOWED_ORIGINS`, `ADMIN_API_TOKEN`, `IP_HASH_SALT`, `ALERT_WEBHOOK_URL` — security, operations and observability.
- `VITE_API_BASE_URL` — **public** URL for browser API calls. Never store secrets in any `VITE_*` variable.

## Feature ownership

- General navigation and layout: `src/App.tsx`, `src/components/common/`.
- Customer pages: `src/components/pages/`.
- Shared quote shape and validation: `src/shared/quoteSchema.ts`.
- Company details and regional branding: `src/config/company.ts`.
- API routing resolution: `src/config/api.ts`.
- Server HTTP endpoints and middleware: `server.ts`.
- Persistence and retries: `server/persistence.ts`, `server/emailOutbox.ts`, `server/supabaseEmailWorker.ts`, `server/supabaseRest.ts`.
- Database migrations: `supabase/migrations/`.
- Automated checks: `tests/` and `.github/workflows/`.

## Safe change workflow

1. Branch from current `main`; do not force-push shared branches.
2. Write a short capability specification identifying customer-visible effects and required backend contracts.
3. Reuse validators and central company configuration.
4. Add tests for invalid input, duplicate submissions, independent notification retries, responsive interaction and error states.
5. Run type checking, build and relevant tests. Inspect GitHub Actions results for the **actual candidate commit**.
6. Open a review PR documenting tests, risks, screenshots or vector previews, rollback and any required external environment changes.
7. Apply approved production database changes separately. Confirm site/API version, two-recipient notifications and provider delivery only in an authorized controlled test.

## Documentation illustrations

Assets in `docs/assets` are repository-local SVGs and do not call external tracking services. They include titles, descriptions and fallback static layouts. SVG animations can be restricted in GitHub renderers or reduced-motion contexts. Do not substitute animated artwork for functional screenshots or operational telemetry.

## Troubleshooting matrix

| Symptom | First inspection |
| --- | --- |
| Quote form cannot reach backend | `src/config/api.ts`, `VITE_API_BASE_URL`, Railway service, CORS |
| Quote submission returns 4xx | Validation contract and Supabase RPC / live schema compatibility |
| Quote created but notifications absent | Outbox rows, worker startup, Resend configuration, sanitized worker status |
| One recipient succeeds, other fails | Independent outbox rows, retries, provider event IDs, inbox confirmation |
| AI estimate unavailable | `GEMINI_API_KEY`, `/api/ai/quote-assist`, service errors |
| Build fails | Node version, dependencies, `npm run lint`, `npm run build` |
| Site layout breaks on mobile | responsive/accessibility workflow and `tests/responsive-a11y.spec.mjs` |

Avoid logging customer PII or API credentials during diagnosis.
