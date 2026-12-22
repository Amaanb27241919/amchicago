# A | M Chicago

Online store for A | M Chicago (Aspire & Manifest), a Chicago streetwear brand. The products come from Shopify; this repo is the custom storefront around them.

**Status:** pre-launch. The site shows a "coming soon" page until `SITE_LOCKED` in `src/App.tsx` is set to `false`.

## Features

- Product pages, collections, filters and search, with the catalogue and checkout handled by Shopify
- Cart, wishlist, recently viewed and related products
- AI product recommendations
- Pre-orders with email confirmation, and an admin page to manage them
- Contact form and newsletter sign-up, both rate-limited
- Staff preview access while the store is locked

## Stack

React, TypeScript, Vite, Tailwind CSS, shadcn/ui and Framer Motion. Shopify Storefront API for products and checkout. Supabase for the database, admin sign-in and edge functions. Resend for email. First built with Lovable.

## Run it locally

```bash
git clone https://github.com/Amaanb27241919/amchicago.git
cd amchicago
npm install
npm run dev        # http://localhost:8080
```

Front-end variables, in `.env`:

| Variable | Used for |
|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase connection |
| `VITE_SHOPIFY_STOREFRONT_TOKEN` | Loading products |
| `VITE_GA_MEASUREMENT_ID` | Google Analytics (optional) |

Secrets for the edge functions are set in Supabase, never in this repo: `EMPLOYEE_ACCESS_PASSWORD`, `RESEND_API_KEY`, `LOVABLE_API_KEY`.

## Layout

```
src/pages/            store pages, plus admin/
src/components/       storefront components
src/lib/shopify.ts    Shopify queries
src/stores/           cart state
supabase/functions/   pre-orders, contact, newsletter, recommendations, staff access
supabase/migrations/  database schema
```
