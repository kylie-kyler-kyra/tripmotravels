# TRIPMO

**Your Trip. Your Stay. Your Way.** — a multi-tenant booking marketplace for Philippine resorts and staycations.

Guests search live availability and book directly with properties (GCash, bank transfer or pay at property). Property owners get a **7-day free trial** when TRIPMO approves their property, then pay a flat monthly subscription per property (₱599 by default, editable by Super Admin). If the trial ends unpaid, the account is frozen until they pay. TRIPMO takes **no commission** and never holds guest money.

## What's in the box

| Area | Highlights |
|---|---|
| Marketplace | Home with Resort / Staycation search, destinations, deals (real promo rates only), search with filters & sorting, property pages with gallery, amenities, availability calendar, live server-side quotes, reviews |
| Booking engine | Server-priced bookings, row-locked inventory (no double booking), idempotent submissions, configurable hold/expiry, recheck on confirm, full status history |
| Payments | Owner-configured GCash / bank / pay-at-property; customers upload proof; **only the owner** can mark funds verified, after stating they checked their account |
| Customer account | Trips, booking detail with payment instructions & countdown, proof upload, cancellation (with cutoff), printable confirmation, favorites, reviews, profile & password reset |
| Owner portal | Dashboard (KPIs, chart, arrivals, go-live checklist), property profile & photos, amenities, accommodations (multi-unit), weekday/weekend/holiday/seasonal/special-date pricing, occupancy calendar & date blocks, bookings workflow, payment methods, subscription renewal |
| Sample listings | 10 fictional, clearly badged “Sample” properties across the 10 destinations so the marketplace can be previewed; never bookable, no reviews, toggle/delete in admin |
| Super Admin | KPIs & MRR, property approval/suspension/edit, subscription payment review, manual extension/suspension, bookings search, users & roles, reports, settings (price, grace, holds, TRIPMO payment details, holidays), audit log |
| Notifications | In-app (realtime + polling) for every booking/subscription event; email outbox delivered by an Edge Function when a provider is configured |
| Security | Supabase RLS on every table, column-level grants, SECURITY DEFINER RPCs for all privileged writes, roles only from `user_roles`, private storage buckets with path-scoped policies |

## Quick start

```bash
npm install
cp .env.example .env.local   # fill in your Supabase URL + publishable key
npm run dev
```

The app needs a Supabase project with the migrations applied. **Read [docs/SETUP.md](docs/SETUP.md)** — it covers creating the project, applying migrations, creating the first Super Admin, storage, auth redirect URLs, emails and Vercel.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Vite dev server |
| `npm run build` | Type-check + production build |
| `npm run typecheck` / `npm run lint` | TypeScript / oxlint |
| `npm test` | All tests (database + unit) |
| `npm run test:db` | Runs every migration in an embedded Postgres (PGlite) and tests booking, pricing, RLS, subscriptions, storage policies |

## Project layout

```
supabase/
  migrations/        ordered SQL: schema, RLS, pricing/search, booking engine,
                     subscriptions/admin, reference data, storage, jobs/grants
  functions/send-emails/   email outbox dispatcher (Resend)
  tests/             PGlite harness + behavioural DB tests
  seed.sql           LOCAL DEV ONLY demo accounts/property
src/
  lib/               supabase client, types, formatting, data hooks
  auth/              AuthProvider (roles from DB), route guards
  components/        UI kit, layouts, search bar, calendar, cards
  pages/public|account|owner|admin
docs/                SETUP, OPERATIONS, ARCHITECTURE (incl. status & blockers)
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the data model, booking/payment/subscription rules, security model and the current implementation status.
