# Momentum Platform Architecture

> Source baseline: `main` at `c5e4f67ae33c76f0b5109a11526ce7c784fcfeaf` (reviewed 2026-12-29). This is architecture documentation, not production certification.

![Architecture diagram](assets/momentum-architecture.svg)

## Design boundaries

1. **Browser frontend:** React 19, Vite 8 and Tailwind CSS 4. Page navigation and UX live in `src/App.tsx` and `src/components`. Public customer inputs are treated as untrusted.
2. **Server boundary:** `server.ts` owns Express JSON parsing, CORS/origin policy, rate limits, validation, admin token middleware, public endpoints and production/static hosting. Secrets stay server-side.
3. **Validation contract:** `src/shared/quoteSchema.ts` defines service categories, load and handling details, normalized quote submission types and validation used by frontend/backend.
4. **Persistence:** `server/persistence.ts` and the Supabase RPC route provide alternative storage paths. Production database schema and migration choice require environment-specific review.
5. **Transactional messaging:** Supabase `email_outbox` rows are claimed and sent through `server/supabaseEmailWorker.ts`. `server/emailOutbox.ts` contains notification templates and the fallback email/SMTP path. Retry idempotency protects against some duplicate-send scenarios; it does not guarantee external inbox acceptance.
6. **Optional AI:** Google Gemini behind `/api/ai/quote-assist` may return advisory equipment, route, estimated-rate and transit suggestions. It cannot confirm carrier availability, regulatory compliance or dispatch orders.

## API contract

| Route | Behavior |
| --- | --- |
| `GET /api/health` | Process health |
| `POST /api/quotes` | Quote validation, idempotency and persistence, optional dispatch |
| `POST /api/ai/quote-assist` | Advisory AI quote assistance |
| `POST /api/contact` | General contact |
| `POST /api/careers` | Driver recruitment lead |
| `GET /api/quotes` | Token-gated quote list |
| `GET /api/admin/quotes` | Token-gated administrator quote read |
| `GET /api/admin/outbox` | Token-gated administrator outbox read |
| `GET /api/version` | Version information |

### Client and backend connection

`src/config/api.ts` selects `VITE_API_BASE_URL` when set. On static site domains it contains a Railway API default. A deployment must ensure CORS is configured for the actual website origin and that the API target is alive. A GitHub Pages static frontend cannot run the Express backend locally; the backend must be separately hosted.

### Quote submission sequence

```mermaid
sequenceDiagram
    actor C as Customer
    participant F as React QuotePage
    participant A as Express API
    participant P as Supabase RPC
    participant W as Outbox worker
    participant E as Resend
    C->>F: Enter and submit quote
    F->>A: POST /api/quotes (idempotency key)
    A->>A: Validate + rate limit
    A->>P: submit_quote_request()
    P-->>A: Persisted quote and outbox work
    A-->>F: Reference + notification state
    W->>P: Claim pending jobs
    W->>E: Send individual recipients
    E-->>W: Provider response
    W->>P: Record per-row outcome or retry
```

**Delivery semantics:** Queue insertion proves job scheduling; a provider message ID means provider acceptance; a provider delivery event is stronger delivery evidence; direct confirmation in each target inbox completes operational acceptance. Never collapse these stages into a single `delivered` assertion.

## Reliability and privacy rules

- Follow `src/shared/quoteSchema.ts` rather than duplicating validators across layers.
- Require rate limits, input caps and HTML escaping on public intake.
- Keep administrator tokens and provider/database keys server-side.
- Limit production logs to stage-level diagnostics; avoid customer names, shipment data, email contents and credentials.
- Prevent running a worker against the wrong Supabase schema. Review `20261119000000_quote_dual_recipient_live_rpc.sql` versus alternate bootstrap SQL before migration.
- Preserve idempotent retries and independent recipient tracking.
- Do not equate client-side corridor estimator data with current geospatial APIs, real-time GPS or guaranteed rate quotes.

## UI modules and public information

Home, About, Services, Fleet, Service Areas, Quote, Contact, Careers, Safety and Company Profile are present in `src/components/pages`. Company names, official contacts, brand tokens and corridors are centralized in `src/config/company.ts`.

## Planned capabilities (not claimed as implemented)

Authenticated customer quote history, real-time shipment GPS tracking, dispatch console, live capacity feeds, automated pricing contracts, electronic proof-of-delivery, and integrations with TMS/ELD providers would require additional data models, authorization, vendor contracts and acceptance testing.
