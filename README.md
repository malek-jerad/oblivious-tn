# OBLIVIOUS.TN — Y2K Streetwear Storefront & Serverless Admin Studio

A lightweight, zero-dependency Tunisian Y2K cyber-grunge streetwear e-commerce storefront and order-management platform built for **Vercel** and **Upstash Redis**.

## Features

- **Trilingual Storefront (`EN` / `FR` / `عربي`):** Complete English, French, and natural Arabic localization with automatic RTL layout flipping (`dir="rtl"`).
- **Cash on Delivery (COD) Checkout:** Nationwide shipping across all 24 Tunisian governorates, 8 DT flat delivery fee, automatic **free delivery on orders over 299 DT** (with a live bag progress bar), optional Instagram handle, optional secondary `+216` phone number, and a shareable Cyber Receipt.
- **Public Customer Order Tracker:** Customers can look up live order status (`PENDING` → `CONFIRMED` → `IN_TRANSIT` → `COMPLETED` / `RETURNED` / `CANCELLED`) using their `OBV-XXXX` reference number without exposing any personal information.
- **Owner Admin Studio (Live CMS):**
  - **Orders & Status:** Search by reference, filter by status, inspect customer/item details, update statuses and internal notes, or delete orders.
  - **Web & Drop Analytics:** Live online visitor count, unique visitors & page views across 24H / 7D / 30D / 1Y / All Time, traffic trend chart, conversion funnel, revenue & AOV, most clicked & top performing articles, traffic sources (Instagram, TikTok, Direct), top categories, governorates, demanded sizes/colors, devices, languages, and peak shopping hour.
  - **Articles & Drop Manager:** Add, edit, delete, or mark items Sold Out with trilingual fields, interactive size chips, custom color swatches/names, and multi-photo galleries (upload directly from device or paste URLs, reorder cover photos).
  - **Categories Manager:** Create, rename (EN/FR/AR), reorder, and remove store categories.
  - **Store Settings & Online/Offline Switch:** Toggle the storefront between `ONLINE // TAKING ORDERS` and `OFFLINE // NOT TAKING ORDERS` (enforced both on the UI and server-side), adjust delivery fees/thresholds, or export a standalone `index.html`.
- **Security Hardening:**
  - Server-verified 2-owner authentication (`SHA-256` + `crypto.timingSafeEqual`) with 12-hour `HMAC-SHA256` signed Bearer tokens.
  - Upstash Redis IP rate limiting on login, checkout, and order tracking, plus a checkout anti-bot honeypot.
  - Authoritative server-side catalog & price verification (prevents client-side price tampering).
  - Strict HTTP security headers and Content-Security-Policy via `vercel.json`.

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, JavaScript, Tailwind CSS (zero build step, zero npm packages)
- **Backend:** Vercel Serverless Functions (Node.js built-in `crypto` + native `fetch`)
- **Database:** Upstash Redis (REST API)
- **Optional Email Alerts:** Resend API

## Project Structure

```text
.
├── index.html          # Single-file storefront, checkout, tracker & Admin Studio
├── vercel.json         # HTTP security headers, CSP & API cache rules
├── README.md
└── api/
    ├── analytics.js    # Privacy-safe web & e-commerce analytics (Redis HyperLogLog + pipeline)
    ├── auth.js         # 2-owner login & HMAC-SHA256 session token issuer
    ├── catalog.js      # Public cached GET & protected owner PUT/DELETE for live store catalog
    ├── checkout.js     # Server-validated COD order creation, rate limiting & Redis persistence
    ├── image.js        # Protected photo uploader & CDN-cached immutable image server
    ├── translate.js    # Protected EN/FR/AR fashion-aware auto-translator
    ├── orders.js       # Protected order lookup, listing, status updates & deletion
    └── track.js        # Public rate-limited, non-PII customer order tracker
```

## Deployment on Vercel

1. Push this repository to a **Private** GitHub repository and import it into **Vercel** (`Framework Preset: Other`, no build command needed).
2. Connect an **Upstash for Redis** database in Vercel (**Storage** tab) so `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` are injected automatically.
3. Add the following **Environment Variables** in Vercel (**Settings → Environment Variables**):

| Variable | Required | Description |
| :--- | :---: | :--- |
| `UPSTASH_REDIS_REST_URL` | Yes | Auto-injected by Upstash Redis integration |
| `UPSTASH_REDIS_REST_TOKEN` | Yes | Auto-injected by Upstash Redis integration |
| `ADMIN_USER_1` / `ADMIN_PASS_1` | Yes | Primary owner login credentials |
| `ADMIN_USER_2` / `ADMIN_PASS_2` | Optional | Secondary owner login credentials |
| `ADMIN_SECRET_WORD` | Yes | Shared secret passphrase required for Admin login |
| `ADMIN_TOKEN_SECRET` | Yes | Random 64-character hex key used to sign HttpOnly session cookies |
| `DATA_ENCRYPTION_KEY` | Recommended | Dedicated 64-character hex key for AES-256-GCM encryption of customer PII & private settings in Upstash Redis (falls back to HKDF-derived key automatically if omitted) |
| `GEMINI_API_KEY` | Optional | Free Google AI Studio key for human-grade EN/FR/AR fashion auto-translation (works out-of-the-box without it too) |
| `JAX_API_TOKEN` | Recommended | Your JAX Delivery merchant API token (`core.jax-delivery.com`) for auto-creating, syncing, and deleting parcels |
| `JAX_DELETE_ENDPOINT` | Optional | Custom JAX delete route override if needed (e.g. `DELETE /api/user/colis/delete/{ean}`); auto-discovered & cached by default |
| `JAX_UPDATE_ENDPOINT` | Optional | Custom JAX update route override if needed (e.g. `PUT /api/user/colis/update/{ean}`); auto-discovered or safely recreated for pending parcels |
| `JAX_SENDER_NAME` / `JAX_SENDER_PHONE` | Optional | Merchant pickup name & 8-digit phone (can also be set in Admin Settings) |
| `JAX_PICKUP_GOVERNORATE` / `JAX_PICKUP_ADDRESS` | Optional | Merchant pickup governorate & address (can also be set in Admin Settings) |
| `GMAIL_SCRIPT_URL` | Recommended | Free Google Apps Script Web App URL (zero SMS, zero domain — sends directly from `obliviousclothingtn@gmail.com`) |
| `GMAIL_SCRIPT_SECRET` | Optional | Shared secret for your Gmail Apps Script (defaults to `ADMIN_SECRET_WORD` if omitted) |
| `MAILJET_API_KEY` / `MAILJET_SECRET_KEY` | Optional | Free Mailjet REST API keys (200 emails/day) |
| `BREVO_API_KEY` | Optional | Free Brevo REST API key (300 emails/day) |
| `BREVO_SENDER_EMAIL` | Optional | Verified Brevo sender email (defaults to `obliviousclothingtn@gmail.com`) |
| `RESEND_API_KEY` | Optional | Alternative Resend API key if using a verified custom domain |
| `ORDER_NOTIFY_EMAIL` | Optional | Destination email for new order notifications |
| `RESEND_FROM_EMAIL` | Optional | Custom verified sender address for Resend |

4. Trigger a **Redeploy** so Vercel loads all environment variables.
