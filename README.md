# Humsafar Forever Love

A matrimonial platform for Pakistani singles and families. Users create a profile, browse and filter matches, manage subscriptions and paid boosts, and complete payments via PayFast. The admin panel handles profile creation, moderation, payments, and event registrations.

## Tech Stack

- **Framework:** Next.js 15 (App Router) + React 18 + TypeScript
- **Styling:** Tailwind CSS + shadcn/Radix UI components
- **Backend / Auth / Storage:** Supabase
- **Payments:** PayFast
- **Email:** Nodemailer (SMTP)
- **SEO:** next-sitemap, structured data, Meta Pixel
- **Deployment:** Netlify

## Features

- Public marketing site (home, about, FAQs, success stories, policies)
- Email/password authentication via Supabase
- Profile creation, editing, image uploads, and privacy controls
- Browse and filter profiles with view limits tied to packages
- Subscription packages, verified badge, boosted profiles, and bank account details
- PayFast checkout with success/failure callbacks
- Event registration with paid entry
- Admin dashboard for profiles, payments, subscriptions, and profile deletion
- Contact form (SMTP), sitemap/robots generation, and canonical URL handling

## Project Structure

```
app/                 Next.js App Router routes
  admin/             Admin dashboard, login, profile & payment management
  api/               Route handlers (contact, payfast, subscriptions, event registrations)
  auth/              Sign-in page
  profiles/, matches/, profile/, packages/, payment/ ...
  layout.tsx         Root layout, metadata, fonts
components/          Shared UI (header, footer, shadcn/ui, profile components)
lib/                 Supabase client, types, and services (subscriptions, filtering, views)
hooks/               Custom React hooks
database/            SQL scripts for Supabase tables, triggers, and policies
public/              Static assets (logos, images, fonts)
middleware.ts        URL canonicalization (trailing slash, duplicates, casing)
```

## Getting Started

### Prerequisites

- Node.js 18.18 or newer
- A Supabase project
- A PayFast merchant account (for payment flows)

### Install and run

```bash
npm install
npm run dev
```

The dev server runs at [http://localhost:3000](http://localhost:3000).

### Environment variables

Create `.env.local` in the project root (values are not committed):

| Variable | Scope | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Public | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public | Supabase anon key (browser client) |
| `SUPABASE_URL` | Server | Supabase URL for server routes |
| `SUPABASE_SERVICE_ROLE_KEY` | Server | Service role key for privileged operations (never expose client-side) |
| `NEXT_PUBLIC_SITE_URL` | Public | Public site URL (auth redirects) |
| `SITE_URL` | Build | Site URL used by next-sitemap |
| `NEXT_PUBLIC_PAYFAST_MERCHANT_ID` | Public | PayFast merchant ID |
| `NEXT_PUBLIC_PAYFAST_SECURED_KEY` / `PAYFAST_SECURED_KEY` | Public / Server | PayFast secured key |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Server | Outgoing mail for the contact form |

Keep secrets out of version control and set them in the hosting provider's dashboard for production.

## Database Setup

All schema changes live in `database/`. Run the relevant `.sql` files in the Supabase SQL Editor in this order:

1. Core tables (`payments_*`, `user_subscriptions_table.sql`, `payfast_transactions.sql`, `event_registrations.sql`)
2. Row-level security and policies (`profile_views_policies.sql`, `payments_final_acceptance_trigger.sql`)
3. Storage policies (`supabase-storage-policy.sql`, `humsafar-user-images-storage-policy.sql`)

See `SUPABASE_SETUP_GUIDE.md` for the payment screenshot bucket and storage policy walkthrough.

## Payments (PayFast)

Checkout pages redirect to PayFast, which calls back to:

- `app/api/payfast/success` — subscription/boost payments
- `app/api/event-registrations/payfast-success` and `payfast-failure` — event registration

Server routes use the Supabase service role key to persist and verify transactions. Set the callback URLs in the PayFast dashboard to match the deployed domain.

## Build and Deploy

```bash
npm run build     # production build
npm run start     # serve the production build locally
```

`npm run build` runs `next-sitemap` in the postbuild step to regenerate `sitemap.xml` and `robots.txt` in `public/`. The project is configured for Netlify via `netlify.toml`; set the environment variables in the Netlify UI. If deploying elsewhere, use the Next.js build output and keep `middleware.ts` support enabled.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Production build + sitemap generation |
| `npm run start` | Serve the production build |
| `npm run lint` | Run Next.js linting |

## Notes

- `next.config.js` is the active config (Next.js resolves `.js` first); `next.config.mjs` is a legacy alternative kept in the repo. Make changes in `next.config.js` to avoid confusion.
- `paymentlivee.php` is a legacy payment callback script; the current flow runs through the Next.js API routes.
