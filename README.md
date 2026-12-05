# TM Original Store: Business Management Platform

One Next.js application with three experiences on one Supabase (PostgreSQL) database:

| Area | Route | Who |
|---|---|---|
| **Storefront** (e-commerce catalog, inquiry-based, no checkout) | `/`, `/products`, `/products/[slug]`, `/categories/[slug]`, `/contact`, `/location` | Everyone |
| **Admin** | `/admin/*` | Staff with `admin.access` |
| **POS (cashier)** | `/pos`, `/pos/invoices`, `/receipt/[id]` | Staff with `pos.access` |
| **Staff login (hidden)** | `/access/<STAFF_LOGIN_KEY>` | Only people who know the secret URL |

> **Everything below was written without network access.** Nothing was installed, built, or run against a real
> Supabase project. Read [What is untested](#9-what-is-untested) before relying on it.

---

## 0. How do I get in? (owner and staff)

There is no login button on the public site on purpose. You get in through **one private URL**:

```powershell
npm run login-url        # prints: http://localhost:3000/access/<your STAFF_LOGIN_KEY>
```
1. Open that URL, sign in with the owner email/password you created with `npm run owner:init`.
2. The owner and admins land on `/admin`; cashiers land on `/pos`. The same URL works for everyone; **what each person sees depends on their role and permissions.**
3. To add a worker: **المستخدمون → مستخدم جديد**, give them email + password, then send them the private URL (privately).
4. **On a phone:** open the private URL once and tap **«تثبيت التطبيق»** (Android) or Share → *Add to Home Screen* (iPhone). A home-screen icon with the TM logo is created that opens the system like an app.
   The public site can be installed the same way (it has its own icon and manifest).

## 1. Hidden staff login (anti-hacking design)

There is **no public login page and no login link anywhere on the site.**

- The login lives at `/access/<STAFF_LOGIN_KEY>`. Any other value gives an ordinary **404**.
- Anonymous visitors requesting `/admin`, `/pos` or `/receipt/*` also get a plain **404** (no redirect to a login), so the
  existence of those areas is not revealed.
- `robots.txt` disallows them, and the login page is `noindex`.
- Failed logins are throttled (5 failures / 15 minutes per IP and per email), errors are generic, and sign-ups are
  disabled in Supabase (step 2.3).
- Real authorization does not depend on hiding: every private page re-checks permissions **on the server**, and Postgres
  RLS enforces the same rules for any direct database access.

Generate a key (PowerShell): `[guid]::NewGuid().ToString("N")`, put it in `.env.local` as `STAFF_LOGIN_KEY`, and bookmark
`http://localhost:3000/access/<that key>`. Treat the URL like a password; do not share it in screenshots.
The throttle is in-memory (per server instance). On serverless hosts it is a speed bump, not a guarantee; the secret URL,
Supabase's own Auth rate limits, and strong passwords are the other layers.

## 2. Setup, step by step (Windows / PowerShell)

### 2.1 Install
```powershell
npm install
copy .env.example .env.local
```

### 2.2 Fill `.env.local`
From Supabase **Project Settings → API**: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`,
`SUPABASE_SERVICE_ROLE_KEY` (**server only, never share**). Then `NEXT_PUBLIC_SITE_URL`, `STAFF_LOGIN_KEY` (section 1),
and `OWNER_EMAIL` / `OWNER_FULL_NAME` (used once by `owner:init`).

### 2.3 Lock down sign-ups
Supabase **Authentication → Sign In / Providers → Email**: turn **off** "Allow new users to sign up".

### 2.4 Apply the 10 migrations in order
Supabase **SQL Editor**: open each file in `supabase/migrations/` in filename order, paste, **Run**.
(Or `supabase link` + `supabase db push`.) If you already applied 1–6 earlier, apply **7 to 10** only.

| # | File | Purpose |
|---|---|---|
| 1 | `…001_foundation.sql` | Extensions, privilege hardening, helpers |
| 2 | `…002_core_tables.sql` | All tables |
| 3 | `…003_security_functions.sql` | Permissions, owner protection, immutability, price history, audit |
| 4 | `…004_auth_users_guard.sql` | Protects the owner's Auth account |
| 5 | `…005_rls_policies.sql` | Row Level Security and grants |
| 6 | `…006_seed_reference_data.sql` | Roles, permissions, settings (no demo data) |
| 7 | `…007_service_role_grants.sql` | **Fixes the `permission denied for table profiles` error** |
| 8 | `…008_settings_extras.sql` | Hero/about settings, SKU sequence |
| 9 | `…009_business_functions.sql` | `save_product`, pricing engine, `create_sale`, `reverse_invoice`, analytics |
| 10 | `…010_set_product_price.sql` | Calculator "apply price" |

### 2.5 Create the PLATFORM_OWNER
```powershell
npm run owner:init
```
### 2.6 Verify the database (paste each file into the SQL editor; every line must say PASS)
1. `supabase/tests/verify_phase1.sql`: owner protection, immutability, price history, RLS.
2. `supabase/tests/verify_business.sql`: sale totals, idempotency, bulk pricing with exclusion, snapshots, returns, analytics.

Both run in a transaction that is rolled back.

### 2.7 Run
```powershell
npm run typecheck     # first: fix any type nits
npm run dev
```
Open `http://localhost:3000/access/<STAFF_LOGIN_KEY>`, sign in as the owner.

## 3. First-use workflow
1. **الإعدادات**: confirm phones, address, map link; paste your Cloudinary logo URL.
2. **الأقسام**: create categories (with a Cloudinary image URL each).
3. **المنتجات**: add products (cost, price, images, specs). They appear in the storefront immediately.
4. **المستخدمون**: create cashiers (and admins, owner only). Set each cashier's discount limit.
5. **POS** (`/pos`): sell. **الفواتير**: inspect, return, cancel. **التحليلات**: reports.

## 4. What each phase delivers

- **Products and categories**: full CRUD, SKU auto-generation (`TM-000001`) or manual (unique, case-insensitive), Cloudinary URL images
  (preview, reorder, remove), specifications, archive/restore (never hard delete), price lock, price/cost history timeline per product.
- **Pricing engine**: pick a category, adjustment type (+/-%, +/- fixed, fixed price, recalculate from cost), see a **preview table**
  (old, change, new, status), mark each product *apply / exclude / custom price*, locked prices are skipped, confirm, applied
  atomically in one DB transaction with a pricing batch and history rows. **Calculator** with the 8 methods, markup vs margin
  (1000 EGP: 20% markup = 1200, 20% margin = 1250: verified by an executed test), expenses, rounding, full breakdown,
  copy, or apply to a product.
- **Storefront**: top contact bar, sticky header with search, dynamic category strip and sidebar, hero, featured / offers / new
  rows (admin-controlled), filters (search, category, sort, discounted, available), product pages with gallery, specs, discount
  badge, inquiry box ("visit the branch" message, call, WhatsApp, Google Maps), contact and location pages, footer. All text comes from settings.
- **POS**: product grid with images, category tabs, debounced search, **SKU/barcode + Enter adds instantly**, quantities, per-line
  discount and notes, invoice notes, cash/card/other, change calculation, F2 = search, F9 = complete, idempotent checkout,
  thermal (58/80 mm) and A4 receipts, "my invoices".
- **Invoices (admin)**: filters (number, product, cashier, category, payment method, status, dates), full detail with original price,
  sold price, **cost at sale time**, discount, profit per line; partial returns and cancellations as separate reversal records.
- **Analytics**: sales/cost/profit/discounts/invoices/average/units/best category with **comparison to the previous period**,
  daily trend chart, top/bottom products by units, revenue, profit, margin, category table, **profit per pricing period** of a
  product (derived from sale snapshots), data-driven insights, CSV export (opens in Excel) and print.
- **Users**: create users (owner creates admins; admins create cashiers), edit role/status/discount limit, **per-user permission
  overrides**, password reset, audit-logged. **Audit log** viewer with filters and JSON diffs.

## 5. Security model (summary)
- Layers: middleware (404 for anonymous) → server-side `requirePermission()` on every page/action → Postgres RLS and triggers.
- **PLATFORM_OWNER** is protected in the database: one-owner unique index; triggers forbid delete / disable / demote / re-identify for
  everyone (including the service role); promotion only inside `bootstrap_owner()`; `auth.users` triggers block deleting/banning the owner.
- **Cashiers cannot forge totals**: the browser sends only product ids, quantities, discounts and notes. `create_sale()` re-reads prices
  and costs, enforces discount limits, stock, validates payment, creates a unique invoice number, and writes everything atomically.
- **Financial history is immutable**: invoice items, payments, reversals, price history and audit rows cannot be updated or deleted;
  invoices cannot be deleted and their financial columns are frozen.
- **Costs are hidden**: `purchase_cost` is in `product_costs` (RLS `pricing.view`). The POS search function returns no costs.
- The service role key is used only in server code (`server-only` import) and the owner script.
- CSV export neutralises spreadsheet-formula injection.

## 6. Assumptions (change if wrong)
1. Inventory is **off** by default (Settings toggle). When on, sales deduct stock for products with tracking enabled, returns can restock, and stock cannot go negative.
2. A product's `discount_percent` produces a generated `discounted_price`; the original price is never overwritten. Per-line POS discounts are separate (`discount_amount`).
3. "Total discounts" in analytics = product discounts + POS line discounts, proportional to net quantity.
4. "Recalculate from cost" uses **markup on cost** (value % over cost). Weeks start on Saturday. Day boundaries use Cairo time (DST-aware).
5. Invoice numbers: `PREFIX-YYMMDD-000123`; gaps can occur after rolled-back sales.
6. Cashiers with `invoices.view` see their own invoices; the receipt page and invoice rows include cost columns at database level, but no cashier screen displays them.
7. Excel export is CSV with a UTF-8 BOM (opens directly in Excel); there is no `.xlsx` generation.
8. I added permissions `admin.access` and `pos.access`.

## 6b. Design and phones
- **Modern, mobile-first.** Light airy surfaces, soft radii, hairline borders, restrained shadows; blue is the accent, red only for discounts and the
  main sale actions. Fonts: **Readex Pro** (Arabic + Latin) and **Inter** (numerals). The whole look lives in plain CSS in `src/app/globals.css`
  (design tokens + semantic classes such as `.btn`, `.card`, `.p-card`, `.hero`); change it there.
- **Phones get an app experience:** translucent app bar with a large search field, category chips, swipe carousels, a **floating tab bar**
  (Home / Products / Offers / Call / Location) that becomes a *Call · WhatsApp · Branch* bar on product pages, swipeable product gallery,
  collapsible filters, notch-safe spacing. Admin: app bar + slide-in drawer. POS: Products / Invoice panes with a floating total bar.
- **Large screens** get the full layouts (sidebar rail, hero with glass cards, 5-column rows, light admin sidebar).
- Icons (tab, iOS, Android/PWA) are generated from the logo.
- **Visually checked** in a headless browser for: storefront home/list/product (phone + desktop), admin dashboard (phone + desktop) and staff login (phone),
  using the real components with sample data and a fallback Arabic font. **Not visually checked:** the POS screen, receipts, and the other admin pages.
  Wide admin tables still scroll horizontally on phones.

## 7. Brand
The real TM logo is installed at `public/brand/tm-logo.png` (used in the storefront header, login, admin, POS and receipts). Brand colors were sampled from it:
blue `#001A91`, red `#E70103` (tokens in `src/app/globals.css`). You can override the logo from **Settings → logo URL** (Cloudinary).

## 8. Commands
`npm install` · `npm run dev` · `npm run login-url` · `npm run typecheck` · `npm run lint` · `npm test` · `npm run build` · `npm start` · `npm run owner:init` · `npm run db:types`

## 8b. Speed (what was done and why)
- **Public pages are cached.** The storefront reads the catalog with a cookie-less client and Next's data cache (60 s, tagged `catalog`), so Vercel serves
  pages from its edge instead of querying the database on every visit. **When you save a product, price, category or setting in the admin, the cache is purged
  immediately** (`revalidateStorefront()`), so customers see changes at once.
- **No auth work on public pages.** The login middleware now runs only on `/admin`, `/pos`, `/receipt`, `/access`: visitors skip a Supabase round trip.
- **Images are resized by Cloudinary.** `src/lib/images.ts` turns your Cloudinary links into right-sized `f_auto,q_auto` versions (WebP/AVIF, 1x/2x), so phones
  download kilobytes, not megabytes. Images are lazy-loaded, the first product image is high priority, and the connection to Cloudinary opens early.
- Skeleton loading screens, a friendly error page, a sitemap and Google product data (price/availability) for search results.
- **Server region:** `vercel.json` pins functions to Frankfurt (`fra1`), the closest to Egypt. When you create your Supabase project, choose **eu-central-1 (Frankfurt)** too.

## 8c. Launch on GitHub and Vercel

**A. Put the code on GitHub (private repository)**
1. Install Git (https://git-scm.com) and create a GitHub account.
2. GitHub → **New repository** → name `tm-store` → **Private** → do **not** add a README or .gitignore → Create.
3. In the project folder (PowerShell):
```powershell
git init -b main
git add .
git status          # CHECK: .env.local must NOT appear in this list (it is ignored). package-lock.json SHOULD appear.
git commit -m "TM Original Store platform"
git remote add origin https://github.com/<your-username>/tm-store.git
git push -u origin main
```
4. If you ever commit a secret by mistake, **rotate it** (generate a new key in Supabase): deleting the file later does not remove it from history.
5. Every push runs the checks in `.github/workflows/ci.yml` (tests, build, type check) on GitHub, with placeholder secrets only.

**B. Deploy on Vercel**
1. https://vercel.com → sign up with GitHub → **Add New → Project** → import `tm-store`. Framework is detected automatically (Next.js).
2. Before clicking Deploy, add **Environment Variables** (Production and Preview):

| Name | Value |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | your project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | anon / publishable key |
| `SUPABASE_SERVICE_ROLE_KEY` | **rotated** service role key (server only) |
| `STAFF_LOGIN_KEY` | a NEW random value for production (`[guid]::NewGuid().ToString("N")`) |
| `NEXT_PUBLIC_SITE_URL` | `https://<your-project>.vercel.app` first; your own domain later |

   Do **not** add `OWNER_EMAIL`, `OWNER_FULL_NAME`, `OWNER_PASSWORD` on Vercel.
3. **Deploy.** When it finishes, open the URL, then set `NEXT_PUBLIC_SITE_URL` to that exact URL and **Redeploy** (so the sitemap and share previews use it).
4. Supabase → **Authentication → URL Configuration**: set **Site URL** to the production URL (and add it to Redirect URLs).
5. Your private staff login on production is `https://<your-site>/access/<production STAFF_LOGIN_KEY>`. Bookmark it; install it as an app on phones.
6. **Custom domain:** Vercel → Project → Settings → Domains → add your domain and follow the DNS instructions at your registrar; then update `NEXT_PUBLIC_SITE_URL` and the Supabase Site URL.
7. **From now on:** `git add . && git commit -m "message" && git push` deploys automatically. Pull requests get their own preview URLs.

**C. Go-live checklist**
- Rotate the secrets that were ever shown in screenshots or chat (Supabase service role key; the old owner password).
- Supabase: sign-ups disabled; both verify SQL scripts pass; owner created.
- On the live site: home loads, a product page opens, `/products?q=` search works, `/access/<key>` logs in, a test sale prints a receipt, then **cancel that test invoice** from the admin.
- Phone test: add to home screen, check the bottom bar, the product action bar (call / WhatsApp / branch), and POS on a tablet.
- Add real products with Cloudinary photos so the hero and rows are populated.

## 9. What is untested
- **Nothing has been built or deployed from this environment** (no network). Specifically unverified: the cache/ISR behaviour on Vercel, the GitHub Actions run, `next build`.
- **Nothing has run.** `npm install`, `typecheck`, `build`, and all SQL are unexecuted. What *was* done: all 112 TS/TSX files parse with 0 syntax
  errors; all imports resolve and every imported name is exported; no client component imports server-only modules; the code type-checks against
  loose stubs of third-party packages (so only my own logic was checked, not React/Next/Supabase typings); SQL migrations are structurally consistent
  (balanced quoting, defined functions, RLS on every table, `RAISE` placeholders match arguments); the money and pricing-calculator arithmetic was
  **executed** and its spec examples pass.
- **SQL run-time behaviour** (RLS, triggers, `create_sale`, `reverse_invoice`, pricing, analytics) is unverified until you run the two verify scripts.
- **Browser behaviour** (RTL layout, visual design, POS interactions, printing, the anonymous-404 middleware rewrite) has not been seen.
- The `auth.users` triggers depend on your Supabase project permitting them.
- `next/font/google` needs internet at build time.
- No automated end-to-end tests exist. Unit tests exist only for money/calculator (`npm test`).
- **Not built:** `.xlsx` export, persistent (database-backed) login throttling, product barcode field separate from SKU (SKU doubles as barcode), email flows.
