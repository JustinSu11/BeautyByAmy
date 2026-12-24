# BeautyByAmy — Codebase Appendix

A directory-by-directory and file-by-file reference for developers. Describes what each file does,
why it exists, and any non-obvious conventions.

**When to update this file:** Any time a file or directory is added, removed, renamed, or its
purpose meaningfully changes. Also update when a module gains or loses a major responsibility.
Keep it in sync with reality — a stale appendix is worse than no appendix.

---

## Repository Root

```
BeautyByAmy/
├── src/                      Application source code
├── public/                   Static assets
├── drizzle/                  Auto-generated SQL migrations
├── scripts/                  One-time database seed scripts
├── supabase/                 Legacy schema reference (superseded by Drizzle)
├── docs/                     Developer documentation (you are here)
├── node_modules/             Installed dependencies
├── make-lash-waiver-fillable.mjs   One-time PDF utility script (see below)
├── seed-waiver-test.mjs      Dev-only script for testing the waiver flow locally
├── package.json              Project dependencies and scripts
├── package-lock.json         Lockfile
├── drizzle.config.ts         Drizzle Kit configuration
├── middleware.ts             Next.js Edge middleware (admin auth guard)
├── next.config.ts            Next.js configuration
├── vercel.json               Vercel cron job configuration
├── vitest.config.ts          Vitest test runner configuration
├── tailwind.config.mjs       Tailwind CSS configuration
├── postcss.config.mjs        PostCSS configuration
├── components.json           shadcn/ui configuration
├── eslint.config.mjs         ESLint flat config
├── tsconfig.json             TypeScript configuration
├── .env                      Local secrets — NOT committed (gitignored)
├── .env.example              Template showing required env vars
├── CLAUDE.md                 Project orientation for developers / AI sessions
└── README.md                 Public-facing project README
```

### `make-lash-waiver-fillable.mjs`
One-time developer utility run from the repo root to generate the fillable lash waiver PDF.

```
node make-lash-waiver-fillable.mjs
```

**Input:** `C:\Users\justi\Downloads\eyelash-waiver-flat.pdf` (exported from Word)
**Output:** `public/waivers/lash-waiver.pdf`

Uses `pdf-lib` to overlay AcroForm fields (text inputs, checkboxes, radio groups) onto the
flat PDF at precise coordinates. Re-run only if the Word source document changes; the output
PDF is committed and served statically.

---

## `docs/`

```
docs/
├── APPENDIX.md          This file — full codebase reference
├── DECISIONS.md         Architecture decision log (what, why, alternatives considered)
└── superpowers/
    └── plans/           AI-assisted implementation plans (historical, for reference)
```

---

## Top-Level Config Files

### `middleware.ts`
Edge middleware that runs before every matched route. Currently guards all `/admin/*` routes —
if the request has no valid NextAuth session, it redirects to `/login`. Uses `auth()` from
`@/lib/auth`.

### `vercel.json`
Configures Vercel-managed cron jobs. Currently declares one job:
- **`/api/cron/waiver-reminders`** — runs daily at 10:00 AM UTC

### `drizzle.config.ts`
Tells Drizzle Kit where the schema lives, where to write migrations, and how to connect to the
database. Used by `npx drizzle-kit push` (apply schema to DB) and `npx drizzle-kit generate`
(generate SQL migration files).

---

## `src/app/` — Pages and API Routes

Next.js App Router. Each folder is a route segment. `page.tsx` renders the UI; `route.ts`
handles HTTP requests (API routes); `layout.tsx` wraps child segments.

```
src/app/
├── layout.tsx                Root layout — sets <html> metadata, wraps all pages in providers
├── globals.css               Global CSS — Tailwind base layer + CSS custom properties
├── page.tsx                  Home / landing page
│
├── booking/
│   └── page.tsx              Multi-step booking flow (service → date/time → customer info → payment)
│
├── services/
│   └── page.tsx              Full service catalog, grouped by category with sticky nav
│
├── gallery/
│   └── page.tsx              Public photo gallery — fetches images from Cloudinary via DB
│
├── contact/
│   └── page.tsx              Contact information and location
│
├── policies/
│   └── page.tsx              Cancellation policy, late policy, COVID policy
│
├── waiver/
│   ├── page.tsx              Waiver landing page — validates token, decides which form variant
│   └── waiver-form.tsx       Multi-step HTML waiver wizard (lash / PMU / re-consent variants)
│                             Note: superseded by the PDF-email approach; kept for fallback
│
├── login/
│   └── page.tsx              Admin login page — Google OAuth via NextAuth
│
├── admin/
│   ├── layout.tsx            Admin shell — wraps all admin pages with sidebar navigation
│   ├── page.tsx              Admin dashboard (overview / redirect to waivers)
│   ├── waivers/
│   │   └── page.tsx          Waiver log — table of all signed waivers with customer + date
│   ├── services/
│   │   └── page.tsx          Service management — view, create, edit, delete services
│   ├── gallery/
│   │   └── page.tsx          Gallery management — upload, reorder, delete gallery images
│   ├── images/
│   │   └── page.tsx          Site image management — hero, meet-amy, and other site-wide images
│   └── announcements/
│       └── page.tsx          Announcement banner management — set/clear the sitewide banner
│
└── api/
    ├── auth/
    │   └── [...nextauth]/
    │       └── route.ts      NextAuth catch-all route — handles OAuth callbacks
    │
    ├── booking/
    │   ├── availability/
    │   │   └── route.ts      GET — returns `{ availableDays: number[] }` for a given month.
    │   │                     Params: `serviceVariationId`, `year`, `month` (0-indexed).
    │   │                     Calls Square SearchAvailability; used by the booking calendar
    │   │                     to disable days with no open slots.
    │   └── slots/
    │       └── route.ts      GET — returns `{ slots: SquareTimeSlot[] }` for a given day.
    │                         Params: `serviceVariationId`, `year`, `month`, `day`.
    │                         Each slot: `{ time: string (HH:MM), startAt: string (UTC ISO) }`.
    │                         Used by the time-slot grid component.
    │
    ├── bookings/
    │   └── route.ts          POST — creates Square customer, saves card on file, creates Square
    │                         appointment, inserts booking + waiver token to DB, sends waiver
    │                         email via Resend if required
    │
    ├── waivers/
    │   └── sign/
    │       └── route.ts      POST — validates waiver token, inserts signed waiver to DB,
    │                         marks token used, stamps waiverReceivedAt, appends Square note
    │
    ├── cron/
    │   └── waiver-reminders/
    │       └── route.ts      GET (cron) — runs daily at 10 AM; finds bookings within 3 days
    │                         that still need a waiver and sends SMS reminders via Twilio
    │
    └── admin/
        ├── services/
        │   ├── route.ts          GET all / POST new service
        │   └── [id]/route.ts     GET one / PATCH / DELETE service by ID
        ├── gallery/
        │   ├── route.ts          GET all / POST upload gallery image (Cloudinary); POST also
        │   │                     accepts optional `beforeFile` to upload a before/after pair
        │   └── [id]/route.ts     PATCH — add or replace the "before" image on an existing card
        │                         (uploads to Cloudinary, deletes old before if present)
        │                         DELETE — removes card from DB and deletes both after + before
        │                         assets from Cloudinary
        ├── announcements/
        │   ├── route.ts          GET active / POST new announcement
        │   └── [id]/route.ts     DELETE announcement by ID
        ├── site-images/
        │   └── route.ts          GET all / POST upload site-wide image (hero, meet-amy, etc.)
        └── waivers/
            ├── route.ts          GET all waivers (admin list)
            ├── [id]/route.ts     GET waiver detail by ID
            └── [id]/download/
                └── route.ts      GET — streams a waiver PDF download (currently a stub for
                                  digital waivers; PDF-email approach means signed PDFs live in
                                  the client's inbox, not in our storage)
```

---

## `src/components/` — React Components

Organized by feature area. Components are client or server as indicated.

```
src/components/
├── ui/                          Primitive UI components (shadcn/ui generated)
│   ├── button.tsx
│   ├── card.tsx
│   ├── input.tsx
│   ├── label.tsx
│   ├── navigation-menu.tsx
│   ├── scroll-area.tsx
│   ├── sheet.tsx                Mobile drawer/sheet primitive
│   ├── sonner.tsx               Toast notification component (wraps Sonner library)
│   └── spa-icon.jsx             Custom SVG spa/leaf icon
│
├── gallery/
│   └── gallery-client.tsx       Client component powering the public /gallery page.
│                                Renders a 2-col mobile grid and 3-col masonry desktop layout.
│                                Each card is a before/after carousel (2-frame if `beforeUrl` set,
│                                1-frame otherwise). Clicking a card opens a fullscreen modal
│                                with crossfade and keyboard navigation (← → for before/after,
│                                Esc to close). Exports `GalleryClient` and `GalleryCard` type.
│
├── landing/                     Sections rendered on the home page
│   ├── hero-section.tsx         Full-bleed hero with CTA button
│   ├── featured-services-section.tsx   Highlighted service cards
│   ├── gallery-section.tsx      (Unused — kept for reference.) Was the landing-page gallery
│   │                            preview. The portfolio section was removed from the home page;
│   │                            gallery images now power /gallery exclusively.
│   ├── meet-amy-section.tsx     Artist bio and photo
│   ├── testimonial-section.tsx  Customer review cards
│   └── cta-section.tsx          Bottom call-to-action band
│
├── booking/                     Components used in the multi-step booking flow
│   ├── booking-steps.tsx        Step indicator / progress bar
│   ├── booking-header.tsx       Page header with step title
│   ├── booking-summary.tsx      Sidebar summary of selected service + date
│   ├── booking-calendar.tsx     Date picker (fetches Square availability)
│   ├── time-slot-grid.tsx       Grid of available time slots for a selected date
│   ├── service-card.tsx         Individual service option card
│   ├── service-list.tsx         Scrollable list of services filtered by category
│   ├── service-dropdown.tsx     Category filter dropdown
│   ├── confirm-modal.tsx        Final confirmation modal before submitting booking
│   └── mobile-booking-bar.tsx   Fixed bottom bar showing summary on mobile
│
├── services/
│   └── services-sticky-nav.tsx  Category navigation that sticks to top while scrolling
│
├── admin/                       Components used only in admin pages
│   ├── admin-sidebar.tsx        Left navigation sidebar for all admin pages
│   ├── service-table.tsx        Data table for listing and managing services
│   ├── service-form.tsx         Create/edit form for a single service
│   ├── gallery-grid.tsx         Drag-to-reorder grid of gallery images
│   ├── image-uploader.tsx       Drag-and-drop image upload widget
│   └── waiver-upload-form.tsx   Form for Amy to manually upload a signed waiver PDF
│
├── announcement-banner.tsx      Sitewide dismissible announcement banner (shown at top of every page)
├── site-nav.tsx                 Public site navigation header
└── site-footer.tsx              Public site footer
```

---

## `src/lib/` — Shared Utilities and Service Integrations

Server-side modules. None of these are safe to import in client components unless noted.

```
src/lib/
├── auth.ts             NextAuth v5 configuration — Google provider, Drizzle adapter, session
│                       strategy. Exports `auth()` used by middleware and API routes.
│
├── booking-context.tsx React Context + Provider for the multi-step booking flow. Holds
│                       selected service, date, time, `selectedSlotStartAt` (Square's original
│                       UTC ISO timestamp for the chosen slot — used to submit the exact time
│                       to the Bookings API without browser-timezone drift), and customer info
│                       state across steps. Client-only.
│                       Key exports: `selectService` (clears date+time+slot on change),
│                       `setSelectedDate` (clears time+slot on change), `selectTimeSlot`.
│
├── cloudinary.ts       Cloudinary SDK wrapper. Primary exports:
│                       - `uploadImage(buffer, folder)` — uploads a Buffer, returns
│                         `{ cloudinary_id, url, blur_data_url }` (used by gallery + site-image routes)
│                       - `deleteImage(cloudinaryId)` — deletes an asset by public ID
│                       Legacy generic exports also present: `uploadFile`, `deleteFile`.
│                       Used by all admin image upload/delete routes.
│
├── site-images.ts      Server-side helper for public pages. Exports `getSiteImageUrls(slots)`
│                       which queries the `site_images` DB table and falls back to static files
│                       in `public/images/` for any slot not yet overridden by Amy.
│
├── config.ts           Business contact constants shared across the app.
│                       Exports `BUSINESS_NAME`, `BUSINESS_ADDRESS`, `BUSINESS_EMAIL`,
│                       `BUSINESS_PHONE`. Used by site-footer.tsx and email.ts so the
│                       phone/email/address live in one place and never drift.
│
├── email.ts            Resend email client. Exports `sendWaiverEmail()` which attaches the
│                       appropriate waiver PDF (lash / pmu / reconsent) and sends a branded
│                       confirmation email to the client. PDFs are read from public/waivers/.
│
├── logger.ts           Thin logging wrapper (console-based). Provides structured log output
│                       with context objects for server-side errors.
│
├── services-data.ts    Service metadata helpers and inference logic. Key exports:
│                       - `inferMetadata(name)` — infers category, requiresWaiver, requiresDeposit,
│                         waiverValidityDays from a Square service name (used at booking time)
│                       - `inferPublicCategory(name)` — maps a name to one of the three public
│                         menu categories: 'lashes' | 'signature' | 'beauty-bar'
│                       - `inferGroupLabel(name, category)` — returns the sub-group label shown
│                         within a category section (e.g. 'Classic', 'Volume', 'Hybrid', 'Waxing')
│                       - `formatDurationLong(minutes)` — "2 hrs 30 mins"
│                       - `formatPriceDisplay(price)` — "$185" or "Price varies"
│                       - `getServicesByCategory(services, category)` — filter helper
│                       Categories: beauty-bar checked first (wax/tint/threading/henna/
│                       consultation/patch test/correction), then signature (PMU, lamination,
│                       touch-ups), then lashes as default.
│
├── slots.ts            Time slot generation logic. Given Square availability data, produces
│                       a list of bookable slots for a given date filtered by business hours
│                       and existing bookings.
│
├── sms.ts              Twilio SMS client wrapper. Exports `sendSms(to, body)`. Used by the
│                       waiver-reminders cron job to send reminder links.
│
├── square.ts           Square API client and helpers. Exports:
│                       - `squareClient` — authenticated Square SDK instance (sandbox in dev,
│                         production in prod, switched via NODE_ENV)
│                       - `upsertSquareCustomer()` — find-or-create customer by phone
│                       - `saveCardOnFile()` — tokenize and store card to Square customer
│                       - `createSquareAppointment()` — create booking on Amy's calendar
│                       - `appendCustomerNote()` — append text note to Square customer profile
│                       - `fetchAvailableDaysInMonth(serviceVariationId, year, month)` — calls
│                         Square SearchAvailability for the full month and returns an array of
│                         day numbers that have at least one open slot (business timezone-aware)
│                       - `fetchAvailableSlotsForDay(serviceVariationId, year, month, day)` —
│                         returns `SquareTimeSlot[]` for a specific day; each slot has `time`
│                         (HH:MM in business TZ) and `startAt` (Square's original UTC ISO string)
│                       Business timezone: America/Chicago (Mobile, AL = Central). All date
│                       boundary math uses `Date.UTC()` to avoid server-timezone ambiguity.
│
├── utils.ts            General utility functions (cn() class merging helper from shadcn/ui).
│
├── validate.ts         Zod schema for checkout form input. Shared between client form
│                       validation and the POST /api/bookings route body parse.
│
└── waiver-config.ts    Single export: `CURRENT_WAIVER_VERSION` (date string, e.g. '2026-05-05').
                        Bumping this string invalidates all existing waivers and forces everyone
                        to re-sign on their next booking.
```

---

## `src/db/` — Database Layer

```
src/db/
├── index.ts      Creates and exports the Drizzle ORM client (`db`) connected to Neon via
│                 `@neondatabase/serverless`. This is the only place the DB connection is
│                 instantiated — all queries import `db` from here.
│
└── schema.ts     Drizzle table definitions (the source of truth for the DB schema):
                  - `customers`      — one row per unique person; keyed by Square customer ID
                  - `bookings`       — one row per appointment; tracks waiver state
                  - `waiver_tokens`  — single-use signed URLs; expire at appointment start
                  - `waivers`        — signed consent records with expiry window
                  - `services`       — CMS-managed service catalog rows
                  - `gallery_images` — Cloudinary image metadata for public gallery; each row
                                      has `url`/`cloudinary_id` for the after (primary) image
                                      and nullable `before_url`/`before_cloudinary_id`/
                                      `before_blur_data_url` for the before image in a
                                      before/after pair
                  - `site_images`    — Cloudinary image metadata for site-wide design slots:
                                      `hero`, `meet-amy`, `service-lashes`, `service-brows`,
                                      `service-pmu`. Falls back to static files if a slot has
                                      no DB row.
                  - `announcements`  — sitewide banner messages; `scheduled_for` (nullable
                                      timestamp) defers activation until a future date/time
                  - `service_overrides` — stores per-service category overrides set via the
                                      admin panel. Only the override is stored; services not
                                      in this table fall through to `inferPublicCategory()`.
                                      Also stores `sort_order` for manual display ordering.
```

---

## `src/data/` — Static Data

```
src/data/
├── holidays.ts    List of US federal holidays and observed closure dates. Used by the booking
│                  calendar to disable unavailable days.
│
└── services.ts    Legacy static service list (predates the DB-backed services table).
                   Kept for reference; active data comes from the DB / services-data.ts.
```

---

## `src/hooks/` — Custom React Hooks

```
src/hooks/
├── use-mobile.ts          Returns `true` if viewport width is below the mobile breakpoint.
│                          Used to conditionally render mobile vs desktop layouts.
│
├── use-scroll-animate.ts  IntersectionObserver-based hook for scroll-triggered animations.
│                          Returns a ref and a boolean `isVisible`.
│
├── useMediaQuery.ts       Generic media query hook — takes a CSS media query string, returns
│                          a boolean. Used internally by use-mobile.ts.
│
└── useToast.ts            Wrapper around Sonner's imperative toast API for consistency.
```

---

## `src/types/` — Shared TypeScript Types

```
src/types/
├── booking.ts    Types for booking flow state (step identifiers, form values).
└── service.ts    Service type definition shared between services-data.ts and components.
```

---

## `src/tests/` — Tests

```
src/tests/
└── auth.test.ts    Basic auth flow tests (Vitest). Coverage is minimal — testing is an active
                    learning objective for this project.
```

---

## `public/` — Static Assets

Served directly by Next.js at the root URL path. No authentication or processing.

```
public/
├── icon.svg               Favicon (SVG)
├── icon-light-32x32.png   Favicon for light mode
├── icon-dark-32x32.png    Favicon for dark mode
├── apple-icon.png         Apple touch icon
├── admin-preview.html     Static HTML preview of admin UI (design reference, not a live page)
├── images/                Site images (hero photo, Amy headshot, etc.)
└── waivers/               Waiver PDF files attached to booking confirmation emails
    ├── lash-waiver.pdf        Fillable AcroForm PDF for eyelash extension clients
    ├── pmu-consent.pdf        Fillable PDF for first-time permanent makeup clients
    └── pmu-reconsent.pdf      Flat PDF for PMU touch-up clients (re-consent / touch-up form)
```

> **Regenerating `lash-waiver.pdf`:** If the source Word doc changes, export it as a flat PDF,
> place it at `C:\Users\justi\Downloads\eyelash-waiver-flat.pdf`, then run
> `node make-lash-waiver-fillable.mjs` from the repo root. Commit the new PDF.

---

## `drizzle/migrations/`

Auto-generated SQL files produced by `npx drizzle-kit generate`. Applied to the Neon database
with `npx drizzle-kit push`. Do not edit these files by hand — modify `src/db/schema.ts` and
re-run the kit.

---

## `scripts/`

One-time Node.js scripts for seeding the database. Not imported by the application.

```
scripts/
├── seed-services.ts          Seeds the `services` table from the static services-data.ts catalog.
│                             Run once after initial DB setup.
├── seed-gallery.ts           Seeds the `gallery_images` table with initial Cloudinary image records.
│                             Skips rows that already exist (safe to re-run).
├── seed-site-images.ts       Uploads the 5 static site images (hero, meet-amy, service cards)
│                             to Cloudinary and upserts the `site_images` table. Run once to
│                             populate the site-images CMS with the default images.
├── cleanup-gallery-slots.ts  One-time migration: deletes any legacy `gallery-*` rows from the
│                             `site_images` table (those slots no longer exist after the
│                             gallery/site-images separation).
├── migrate-service-categories.ts  One-time migration: remaps stale `service_overrides` category
│                             values from old names ('brows' → 'signature', 'pmu' → 'signature',
│                             'addons' deleted) to the current 3-category system. Safe to re-run
│                             (idempotent). Usage: `npx tsx --env-file=.env scripts/migrate-service-categories.ts`
├── debug-categories.ts       Debug utility: prints a table showing how every Square service is
│                             being categorized — DB override value, inferred value, final result,
│                             and flags stale overrides. Usage: `npx tsx --env-file=.env scripts/debug-categories.ts`
└── generate-transfer-doc.mjs Generates `BeautyByAmy-Transfer-Checklist.docx` — a formatted Word
                              document describing every account Amy needs to take ownership of.
                              One-time use; output committed separately and emailed to Amy.
                              Usage: `node scripts/generate-transfer-doc.mjs`
```

All `.ts` scripts use `npx tsx --env-file=.env scripts/<name>.ts`.

There is also `seed-waiver-test.mjs` at the **repo root** (not inside `scripts/`) — a
development-only script that creates a fake customer + booking + waiver token for testing the
waiver flow locally:

```bash
node seed-waiver-test.mjs [lash|pmu|reconsent]
```

---

## Key Environment Variables

Defined in `.env` at the repo root (see `.env.example` for the full list):

| Variable | Used By | Purpose |
|---|---|---|
| `DATABASE_URL` | `src/db/index.ts`, drizzle-kit | Neon PostgreSQL connection string |
| `NEXTAUTH_SECRET` | `src/lib/auth.ts` | NextAuth session signing secret |
| `NEXTAUTH_URL` | NextAuth | Canonical site URL for OAuth callbacks |
| `GOOGLE_CLIENT_ID` | `src/lib/auth.ts` | Google OAuth app ID |
| `GOOGLE_CLIENT_SECRET` | `src/lib/auth.ts` | Google OAuth app secret |
| `NEXT_PUBLIC_SQUARE_APPLICATION_ID` | booking page (browser) | Square Web Payments SDK init |
| `NEXT_PUBLIC_SQUARE_LOCATION_ID` | booking page (browser) | Square location for availability |
| `SQUARE_ACCESS_TOKEN` | `src/lib/square.ts` | Square server-side API token |
| `CLOUDINARY_CLOUD_NAME` | `src/lib/cloudinary.ts` | Cloudinary account identifier |
| `CLOUDINARY_API_KEY` | `src/lib/cloudinary.ts` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | `src/lib/cloudinary.ts` | Cloudinary API secret |
| `RESEND_API_KEY` | `src/lib/email.ts` | Resend API key for sending waiver emails |
| `TWILIO_ACCOUNT_SID` | `src/lib/sms.ts` | Twilio account for SMS reminders |
| `TWILIO_AUTH_TOKEN` | `src/lib/sms.ts` | Twilio auth token |
| `TWILIO_FROM_NUMBER` | `src/lib/sms.ts` | Twilio sender phone number |
| `CRON_SECRET` | `api/cron/waiver-reminders` | Bearer token Vercel sends to authenticate cron calls |
