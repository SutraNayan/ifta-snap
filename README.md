# Gwinnett IFTA Snap-Audit

AI-powered fuel receipt OCR and quarterly IFTA tax calculator built for Georgia small fleets.

**Live Demo:** https://ifta-snap.vercel.app

---

## What It Does

Small trucking fleets filing Georgia IFTA-100 returns must retain fuel receipts for 4 years and calculate quarterly **Net Taxable Gallons** across jurisdictions. IFTA Snap-Audit turns that workflow into a 3-step mobile-first flow:

1. **Snap or Upload (`/scan`)** — Capture a fuel receipt with a phone camera or upload a photo (JPG, PNG, WebP, or GIF).
2. **AI Vision Extraction (`/api/extract-receipt`)** — Claude Vision (`claude-sonnet-4-5-20250929`) extracts seller name, address, city, 2-letter state code, fuel type, 3-decimal gallons, price per gallon, total price, vehicle unit ID, and receipt date into structured JSON, uploads the original image to Supabase Storage as primary audit evidence, and saves the draft log to Postgres.
3. **Review & Audit Summary (`/audit`)** — Drivers verify and edit extracted fields before finalizing, then enter quarterly fleet and Georgia mileage to calculate Fleet MPG, GA gallons consumed vs. purchased, Net Taxable Gallons, and estimated GA IFTA tax due (`$0.373/gal` for Q1 2026).

---

## Tech Stack

- **Framework:** Next.js 15 (App Router) · React 19 · TypeScript
- **Styling & UI:** Tailwind CSS v4 · shadcn/ui (Radix UI) · Lucide Icons
- **AI Vision OCR:** Anthropic SDK (`@anthropic-ai/sdk`)
- **Database & Storage:** Supabase Postgres (`fuel_logs` table with RLS & audit indexes) + Supabase Storage (`fuel-receipts` bucket)

---

## Project Structure

```text
├── docs/
│   └── ifta-rules.md                        # Georgia IFTA rates, deadlines, and formulas
├── public/
│   └── test-receipt.png                     # Sample Pilot Flying J receipt for OCR testing
├── supabase/
│   └── migrations/
│       └── 20260101000000_create_fuel_logs.sql
└── src/
    ├── app/
    │   ├── page.tsx                         # Landing page & IFTA formula overview
    │   ├── scan/page.tsx                    # 3-step Capture → Review → Save workflow
    │   ├── audit/
    │   │   ├── page.tsx                     # Quarterly audit summary page
    │   │   └── audit-summary-view.tsx       # Calculator, quarter filter, receipt log
    │   └── api/
    │       ├── extract-receipt/route.ts     # Vision OCR + Storage upload + DB insert
    │       └── health/route.ts              # Env, Supabase DB/Storage, and Anthropic checks
    ├── components/
    │   ├── navbar.tsx
    │   ├── site-footer.tsx
    │   ├── scanner/receipt-scanner.tsx      # Camera capture & file upload UI
    │   └── review-card/extracted-data-card.tsx
    ├── lib/
    │   ├── supabase.ts                      # Lazy Supabase client & storage helper
    │   └── ocr/
    │       ├── extract-receipt.ts           # Claude Vision extraction & precision rounding
    │       └── receipt-prompt.ts            # IFTA auditor system/user prompts
    └── types/
        └── fuel-log.ts                      # Shared TypeScript types & GA tax constants
```

---

## Local Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy the example environment file and fill in your credentials:

```bash
cp .env.local.example .env.local
```

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your Supabase anon/public API key |
| `ANTHROPIC_API_KEY` | Your Anthropic API key with Claude Vision access |

### 3. Provision Supabase

1. Run the SQL migration in [`supabase/migrations/20260101000000_create_fuel_logs.sql`](supabase/migrations/20260101000000_create_fuel_logs.sql) against your Supabase database.
2. Create a Storage bucket named `fuel-receipts` (public read if you want direct receipt URLs).

### 4. Run the development server

```bash
npm run dev
```

Open http://localhost:3000 in your browser. You can check your Supabase, Storage, and Anthropic wiring at `GET /api/health`, and test OCR with the sample receipt at [`public/test-receipt.png`](public/test-receipt.png).

---

## IFTA Reference

See [`docs/ifta-rules.md`](docs/ifta-rules.md) for the Georgia Q1 2026 diesel rate (`37.3¢/gal`), quarterly filing deadlines, late payment interest (`GA Code §48-2-40`), 4-year digital retention rule, and Net Taxable Gallons formula.

> **Disclaimer:** Tax figures shown by this application are estimates for informational purposes only. Verify all calculations with a licensed tax professional or CPA before submitting your IFTA-100 return to the Georgia Department of Revenue. This project is not affiliated with or endorsed by the Georgia Department of Revenue or IFTA, Inc.
