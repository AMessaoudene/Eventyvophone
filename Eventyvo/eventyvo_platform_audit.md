# Eventyvo — Full Platform Audit & Enhancement Roadmap

> Analyzed: 2026-05-12 | Covers all 19 active repos

---

## 🔴 Critical Gaps (Blocking Production Readiness)

These issues prevent apps from being shippable right now.

### 1. `eventyvo-attend` — Skeleton only, pubspec needs work
- **pubspec.yaml** is minimal — no `graphql_flutter`, no `flutter_bloc`/state management, no `flutter_local_notifications`, no `firebase_*`
- The `lib/features/` directories exist but need real screens wired to the GraphQL API
- `mobile_scanner` is present — QR scanning compiles — but the offline queue flush, `staffCheckIn` mutation, and session-level check-in need verification
- **Action:** Add `graphql_flutter`, `flutter_bloc`, `firebase_messaging` to pubspec; verify all feature screens compile against real API; add integration tests

### 2. `eventyvo-bot` — **Repo does not exist on disk**
- The directory `d:\eventyvo-bot` does not exist
- The backlog references it for daily event picks (08:00), organizer digest (07:00), and FCM/APNs notification routing
- **Action:** Create repo or document that this is handled by `fennec-back PushService` directly

### 3. `eventyvo-desktop` — Bare Electron shell, no packaging, no auto-update
- Only 2 files: `electron/main.cjs` + `electron/preload.cjs`
- Loads `http://localhost:3000` (the B2B web app) — zero native integration except the sync queue
- No `package:` target for Windows/macOS installers, no `electron-builder` config, no auto-updater
- No tray icon, no offline splash when B2B URL is unreachable (just a raw error HTML dump)
- **Action:** Add `electron-builder`, offline fallback page, tray icon, auto-updater (`electron-updater`), and `electron-store` for settings persistence

### 4. `eventyvo-b2b` — Bare Next.js scaffold (no real pages)
- `src/` exists but was a fresh `create-next-app` — no business dashboard screens visible
- `next.config.ts` is the default stub (130 bytes)
- All backlog features are marked `[x]` but may be stub/placeholder implementations
- **Action:** Audit `src/` directory structure and confirm real pages exist

### 5. `eventyvo-marketplace` — No real payment integration
- Cart/checkout uses `localStorage` (no Stripe integration wired)
- `create-intent` in `eventyvo-pay` returns `501` for non-Stripe providers
- Product catalog is from `src/data/catalog.ts` (static data)
- KYC flow is demo-only
- **Action:** Wire Stripe PaymentIntent from `eventyvo-pay`, replace static catalog with API calls

### 6. `fennec-back` — Many debug/scratch files in root (production hygiene)
- 30+ debug scripts (`debug-*.js`, `fix-*.js`, `test-*.ts`) and SQL files in the project root
- `.env` is committed (90 bytes — likely has secrets)
- Multiple overlapping docker-compose files without a clear "canonical" one
- **Action:** Move debug scripts to `scripts/debug/`, add to `.gitignore`, audit `.env` for secrets

---

## 🟡 Important Enhancements (High Value, Not Blocking)

### `eventyvo-mobile` — Ready but missing store assets & permissions audit
- **Strengths:** Well-structured Flutter app, Firebase, deep links, WebAuthn, AR feature, AI concierge, matchmaking — genuinely impressive feature set
- **Missing:**
  - No `assets/` section in `pubspec.yaml` (app icon, splash screen, font files not declared)
  - `AppShieldWrapper` (screenshot protection) and `AppTrackingTransparency` — verify ATT prompt timing (must be after first meaningful screen, not on launch)
  - No `flutter_native_splash` or `flutter_launcher_icons` configuration
  - `web3/` feature directory — check if wallet connect is real or stub
  - `ar/` feature — ensure AR dependencies are declared (ARCore/ARKit)
  - **Missing pubspec deps:** `graphql_flutter` not in pubspec (uses `http` for API calls — no type-safe GQL client)
- **Action:** Add splash + icon config, audit AR/Web3 stubs, consider migrating to `graphql_flutter`

### `eventyvo-organizers-mobile` — Feature-rich but needs the same pubspec hygiene
- Has 33 feature modules (analytics, billing, wallet, AI assistant, ticket badges, logistics, etc.)
- `pubspec.yaml` is lean (no `graphql_flutter`, no `flutter_bloc`, no chart library for analytics)
- `local_auth: ^2.3.0` (consumer uses `^3.0.1`) — version mismatch could cause issues
- **Action:** Sync `local_auth` version; add `fl_chart` or `syncfusion_flutter_charts` for analytics screens; add `graphql_flutter`

### `eventyvo-front` — Near-production but needs Sentry wiring validation
- Has `sentry.client.config.ts` + `sentry.server.config.ts` + `@sentry/nextjs` — but `.env.production` is only 150 bytes (likely missing `SENTRY_DSN`)
- `next.config.js` at 2.6KB — likely has proper Next.js config
- PWA (`next-pwa`) in dependencies? Verify service worker actually builds on deploy
- **Action:** Verify `SENTRY_DSN` is set in deploy env; test PWA service worker offline mode; validate all i18n (en/fr/ar) locale files are complete

### `eventyvo-admin` — Good but platform fee is read-only
- `/dashboard/feature-flags` exists as a hub but individual toggles TBD
- Platform fee config is read-only (no admin mutation to change it at runtime)
- `getPlatformAdminStats` — confirm this resolver exists in `fennec-back`
- **Action:** Add `adminUpdatePlatformFee` mutation in `fennec-back`; implement feature flag individual toggles; add `adminBroadcastAnnouncement` mutation

### `eventyvo-pay` — Stubs need wiring
- PayPal route returns `501`
- No idempotency key on Stripe `create-intent` (duplicate payment risk)
- Webhook signature verification exists for Stripe — confirm PayPal uses webhook verification too
- `expire-payment-intents` cron: confirm it also cancels associated `fennec-back` orders
- **Action:** Add idempotency keys; wire PayPal; ensure expired payment intents cascade to order cancellation in `fennec-back`

### `eventyvo-articles` — Real but uses JSON file store
- `data/cms-store.json` — not a DB; concurrent writes from Vercel edge functions will corrupt the file
- Newsletter integration logs but doesn't send (needs SMTP/Resend wired)
- Dead-link checker probes URLs but doesn't notify anyone (no email on result)
- **Action:** Migrate to a real DB (Postgres via `fennec-back` or PlanetScale); wire Resend/Nodemailer for newsletter; add email notification on dead-link report

### `eventyvo-careers` — Same JSON store issue
- `data/careers-store.json` — same concurrent write problem as articles
- Resume parsing is `extractEmailHint()` — very basic
- **Action:** Migrate to API-backed store; consider `pdf-parse` for real resume extraction

### `eventyvo-learning` — Multiple stale `.next-*` directories
- 4 stale `.next-*` build directories (`-b-1775098643545`, `-b-1778458309645`, `-build`, `-dev`) eating disk space
- Certificate generation at `/certificate/[token]` uses browser print — no server-side PDF
- **Action:** Clean stale `.next-*` dirs; add `@react-pdf/renderer` for proper PDF certificate generation

### `eventyvo-docs` — Minimal scaffold
- `next.config.js` is 121 bytes — basically default
- GraphQL schema sync script exists (`scripts/fetch-schema.mjs`) — confirm it runs on deploy
- No versioning UI despite changelog content
- **Action:** Ensure `docs:sync` runs in CI/CD; add version selector UI; add search (Algolia or local)

### `eventyvo-links` — Bare minimum
- `package.json` is only 595 bytes
- Click analytics aggregation cron exists but aggregate destination unclear
- Short-link redirect: check if 301 (permanent, cached by browser, bad for analytics) vs 302
- **Action:** Ensure redirects use 302 (or 307); wire click analytics to `fennec-back`; add QR code generation for each short link

### `eventyvo-cdn` — Minimal Next.js app
- Only `app/` directory (App Router) + `eventyvo-design-tokens.css`
- OG image generation route `/api/og/event/[slug]` — verify it actually exists
- **Action:** Add `@vercel/og` for proper OG image generation; add image optimization pipeline; add `purge-orphaned-assets` cron implementation

---

## 🟢 Enhancement Opportunities (New Capabilities)

### Cross-Cutting: Real-time with Socket.IO
- `eventyvo-mobile` already has `socket_io_client` and `RealtimeService`
- `eventyvo-organizers-mobile` has `socket_io_client`
- `fennec-back` needs a Socket.IO gateway (NestJS `@nestjs/websockets` + `socket.io`)
- **Enhancement:** Ship a proper WebSocket gateway in `fennec-back` for: live attendance counts, seat availability, organizer dashboard live metrics

### Cross-Cutting: Unified Push Notification System
- `fennec-back` has `PushService` (FCM + APNs)
- Mobile apps have Firebase set up
- **Gap:** No `FCM_SERVER_KEY`/`APNS_*` verification in CI; no push notification test endpoint in admin
- **Enhancement:** Add `/api/admin/push-test` in `eventyvo-admin`; add push notification preview in `eventyvo-b2b`

### `eventyvo-mobile`: AR & Web3 features
- `ar/` and `web3/` feature directories exist — if these are real, they're major differentiators
- AR: event space preview, badge/ticket scanning overlay
- Web3: NFT-gated events, blockchain-verified tickets
- **Enhancement:** Confirm these are wired; document required native plugin setup (ARCore manifest entries, WalletConnect projectId)

### `eventyvo-organizers-mobile`: Ticket badge printing
- `ticket_badges/` feature module exists
- Desktop app defers to OS print — mobile could use `printing` package for Bluetooth thermal printers
- **Enhancement:** Add `printing` + `pdf` pub packages; implement `BluetoothThermalPrinterScreen`

### `fennec-back`: Meilisearch full-text search
- `MeilisearchSyncService` exists and is in the cron grid
- **Enhancement:** Expose a `/api/v1/public/search?q=` REST endpoint that proxies Meilisearch (so the frontend doesn't need direct Meilisearch access); add search analytics

### `eventyvo-b2b`: AI-powered insights
- `eventyvo-organizers-mobile` has `ai_assistant/` feature
- **Enhancement:** Add AI-powered event performance insights in the B2B dashboard (revenue forecasting, optimal ticket pricing suggestions using `PricingSchedulerService` data)

### `eventyvo-marketplace`: Physical product fulfillment
- Currently order management is UI-only
- **Enhancement:** Add shipping label generation (Shippo/EasyPost API), order tracking updates, delivery confirmation webhook

---

## 📦 Platform-Readiness Checklist (App Store / Production)

### Flutter Apps (mobile + attend)

| Check | `eventyvo-mobile` | `eventyvo-organizers-mobile` | `eventyvo-attend` |
|---|---|---|---|
| `flutter pub get` works | ✅ | ✅ | ✅ |
| Firebase `google-services.json` | ❓ Not checked | ❓ Not checked | ❌ Not in pubspec |
| App icon configured | ❌ Missing launcher icon config | ❌ Missing | ❌ Missing |
| Splash screen | ❌ Not configured | ❌ Not configured | ❌ Not configured |
| Android signing config | ❓ | ❓ | ❓ |
| iOS provisioning | ❓ | ❓ | ❌ No iOS dir checked |
| Privacy manifest (iOS 17+) | ❓ | ❓ | ❓ |
| `graphql_flutter` | ❌ Uses raw `http` | ❌ Uses raw `http` | ❌ Not added |
| State management | ✅ Local state | ❓ Unclear | ❓ |

### Electron Desktop

| Check | Status |
|---|---|
| Packaging (`electron-builder`) | ❌ Not configured |
| Auto-updater | ❌ Not configured |
| Code signing | ❌ Not configured |
| Windows installer | ❌ Not configured |
| macOS `.dmg` | ❌ Not configured |
| Offline fallback UI | ❌ Shows raw error HTML |
| Tray icon | ❌ Not implemented |
| Native menus | ❌ Not implemented |

### Next.js Web Apps

| App | Sentry | PWA | Health routes | Docker | Vercel crons |
|---|---|---|---|---|---|
| `eventyvo-front` | ✅ | ✅ (next-pwa) | ✅ | ✅ | ➖ |
| `eventyvo-admin` | ✅ | ❌ | ✅ | ✅ | ✅ |
| `eventyvo-b2b` | ❌ | ❌ | ❓ | ❌ | ✅ |
| `eventyvo-pay` | ❌ | ❌ | ✅ | ✅ | ✅ |
| `eventyvo-marketplace` | ❌ | ❌ | ❓ | ❌ | ✅ |
| `eventyvo-articles` | ✅ | ❌ | ✅ | ❌ | ✅ |
| `eventyvo-careers` | ❌ | ❌ | ❓ | ❌ | ✅ |
| `eventyvo-learning` | ❌ | ❌ | ✅ | ❌ | ✅ |
| `eventyvo-docs` | ❌ | ❌ | ✅ | ❌ | ❌ |
| `eventyvo-links` | ❌ | ❌ | ❓ | ❌ | ✅ |

---

## 🏆 Prioritized Action Plan

### Tier 1 — Do These First (Unblocks Shipping)

1. **Create / wire `eventyvo-bot`** — or formally document that FCM dispatch lives in `fennec-back` and close the bot repo item
2. **`eventyvo-desktop`:** Add `electron-builder` + packaging scripts + offline fallback page + tray icon
3. **`eventyvo-attend`:** Add `graphql_flutter`, `firebase_messaging`, `flutter_local_notifications` to pubspec; verify all screens compile
4. **`eventyvo-b2b`:** Audit `src/` — confirm real dashboard pages exist; if not, scaffold them
5. **`fennec-back`:** Move debug/scratch scripts out of root; audit `.env` for committed secrets

### Tier 2 — High Impact Before Launch

6. **All Flutter apps:** Configure `flutter_launcher_icons` + `flutter_native_splash`; add `google-services.json` / `GoogleService-Info.plist`; add privacy manifests
7. **`eventyvo-articles` + `eventyvo-careers`:** Migrate from JSON file store to API-backed DB (use `fennec-back` endpoints)
8. **`eventyvo-pay`:** Add idempotency keys; ensure expired intents cascade to order cancellation; validate PayPal webhook verification
9. **`eventyvo-learning`:** Clean stale `.next-*` dirs; implement proper PDF certificates
10. **`eventyvo-marketplace`:** Wire Stripe from `eventyvo-pay`; replace static catalog with live API

### Tier 3 — Enhancements for Competitive Differentiation

11. **Socket.IO gateway** in `fennec-back` for real-time live dashboard
12. **Push notification test console** in `eventyvo-admin`
13. **`eventyvo-links`:** Confirm 302 redirects + QR code generation per link
14. **`eventyvo-cdn`:** Wire `@vercel/og` OG image generation
15. **`eventyvo-organizers-mobile`:** Wire `fl_chart` for analytics; add Bluetooth printer support
16. **AI insights** in B2B dashboard using pricing/revenue data

---

## Summary: What "Won't Be Web and Stuff" Means

> The question is essentially: **"Are the native apps actually native, or are they web wrappers?"**

| App | Reality |
|---|---|
| `eventyvo-mobile` | ✅ Real Flutter native app — substantial feature set, Firebase, AR, Web3 stubs |
| `eventyvo-organizers-mobile` | ✅ Real Flutter native app — 33 feature modules, rich organizer tooling |
| `eventyvo-attend` | ⚠️ Real Flutter app skeleton — needs pubspec work and API wiring |
| `eventyvo-desktop` | ❌ Currently a **web wrapper** — just an Electron shell loading a web URL. Needs native menus, tray, packaging, and offline UI to feel native |

The desktop app is the one that most needs work to feel like a real native application rather than "just a website in a window."
