# Study 10 — Tech, platform, infrastructure, security and AI architecture

2026-11-28 · Antigravity (Gemini 4 Carbon) · 108 sources consulted · 95 verified

## 0. Executive summary

- **Ship a Progressive Web App (PWA) first, defer Google Play (TWA/Capacitor) until organic demand is proven, and defer native iOS/Android (Expo) until US/UK/Nordic expansion.** Android holds `94.84%` mobile OS share in India vs `51.96%` iOS in the US, `50.14%` iOS in the UK, `55.59%–67.06%` iOS in the Nordics, and `63.67%–72.29%` Android across continental Europe (`DE`, `NL`, `FR`) [1–8]; a sub-150 KB PWA avoids low-end Android storage friction, app-store mental-health review delays, Google Play's 12-tester/14-day gate [13], Apple Guideline `4.2` wrapper rejections and Nov 2025 Guideline `5.1.2(i)` AI data-sharing gates [12], US state app-store age-verification mandates (`Texas SB 2420`) [82], and `15%–30%` store commissions [12, 14] *(Confidence: High)*.
- **Adopt a TypeScript modular monolith on Next.js (App Router, Node.js 22 LTS runtime only) deployed to Google Cloud Run in Mumbai (`asia-south1`) and Frankfurt (`europe-west3`), backed by two regional Supabase PostgreSQL projects (`ap-south-1` and `eu-central-1`).** Never rely on framework middleware alone for auth after `CVE-2025-29927` (`CVSS 9.1`) [19]; enforce authentication, authorization, `Idempotency-Key` deduplication, RFC 9457 error envelopes [74], and server-time `next_unlock_at` checks inside every versioned Route Handler and database service [19, 20, 23] *(Confidence: High)*.
- **Challenge Part A's regulatory assumption: Spiral processes GDPR Article 9 Special Category Data and US Consumer Health Data in practice.** Even though Spiral is not therapy or diagnosis, free-text reflections on a life-altering diagnosis, grief, anxiety, sexual orientation, caste humiliation, or faith shifts constitute health, sex-life/orientation, and belief data under GDPR Art. 9(1) and CJEU Grand Chamber rulings (`C-184/20`, `C-252/21`) [33, 79], as well as covered wellness data under the US FTC Health Breach Notification Rule and Washington My Health My Data Act (`RCW 19.373`) [80] and India's DPDP Act 2023 & DPDP Rules 2025 (`G.S.R. 846(E)`, full compliance May 13, 2027) [31, 78]—requiring explicit granular consent, a pre-launch DPIA (Art. 35), zero ad pixels, and strict regional isolation *(Confidence: High)*.
- **Do not use Supabase `pgsodium` Transparent Column Encryption; implement application-layer envelope encryption with per-person DEKs wrapped by Cloud KMS.** Supabase officially marked `pgsodium` pending deprecation due to operational complexity and misconfiguration risk, while keeping Supabase Vault strictly for app secrets [39, 40]. Encrypting sensitive columns in Node.js (`AES-256-GCM` with `AAD = person_id:table:column:row_id`) using one regional KMS Key Encryption Key (KEK) under NIST SP 800-57 Rev. 5 [76] costs `<$15/month` at `100k` MAU vs `$60,000–$1,000,000/month` for one KMS key per user [37, 38] *(Confidence: High)*.
- **Make crypto-shredding backup-proof by isolating wrapped DEKs outside Point-in-Time Recovery (PITR) snapshots and rotating weekly epoch KEKs.** Deleting a row in Postgres leaves ciphertext inside 7-day WAL/PITR backups; storing `person_keys` in a non-PITR Multi-AZ key registry and rotating weekly epoch KEKs satisfies NIST SP 800-88 Rev. 2 (Sept 2025) cryptographic erase [36] and UK ICO GDPR Art. 17 erasure standards [35] without corrupting disaster recovery *(Confidence: High)*.
- **Design explicitly on the premise that no system is unhackable: contain blast radius to near-zero.** Target OWASP ASVS 5.0 Level 2 (plus Level 3 cryptographic and data-protection controls) and map every flow against all 10 items of OWASP Top 10:2025 and OWASP LLM Top 10 (2025) [41–43]; enforce structural zero-content logging so application logs, Sentry EU, and PostHog Cloud EU (preferred over unsupported self-hosted ClickHouse [93]) never receive user prose [45, 46] *(Confidence: High)*.
- **Never use Google AI Studio's Free Tier in production; route Gemini via Vertex AI regional endpoints with Zero Data Retention (ZDR), Dynamic Shared Quota (DSQ) resilience, and multi-provider fallback to Claude or OpenAI.** Google's March 23, 2026 Gemini API Terms prohibit Free Tier use for EEA, UK, and Swiss users, forbid access by anyone under 18, and train on Free Tier inputs [50, 51]; Vertex AI in `asia-south1` (Mumbai) and `europe-west3`/`europe-west4` keeps inference regional and training-free while routing around DSQ `429` bursts and imminent Dec 2026 / Jan 2027 promotional price step-ups [50, 90] *(Confidence: High)*.
- **Deploy a fail-closed, two-tier multilingual safety ensemble—never a single moderation API or keyword filter—and pair it with Indian caste/queer/dialect bias audits.** Peer-reviewed systematic reviews show standalone NLP suicide classifiers suffer wide sensitivity (`41%–88%`), low positive predictive value (`<=1%–15%` at population base rates), degraded F1 on high code-mixing (`CMI > 0.5` in Hinglish/Tanglish), and false-positive bias on queer, trans, Dalit/caste, dialect, disability, and bereavement language [54–58, 69–72, 84–87]. Run a deterministic EN/HI/Hinglish/TA/Tanglish/NL/DE crisis lexicon in parallel with a fast structured LLM classifier (`<350 ms` p95), escalate uncertain turns to a deep model, default any timeout or `5xx` error to `concern`—never `none`—and surface verified active helplines (`Tele-MANAS 14416`, never defunct `KIRAN`) [61, 95] *(Confidence: High)*.
- **Challenge Part A's India free-tier unit economics: giving away all 5 days plus synthesis requires `>5.2%` paid conversion at `₹499` (or `>8.7%` at `₹299`) in India just to break even on uncached AI compute.** Turn-by-turn token maths yields `88,739` tokens per completed 5-day journey, costing `$0.20–$0.34` uncached (`$0.12–$0.17` with prompt caching) [50, 52, 53]. At `₹499` (`~$4.89` net of `18%` GST and `2.36%` Razorpay fee [16])—or `~$2.93` net if priced at `₹299`—a `1.5%–2.0%` conversion rate loses money in India without aggressive prompt caching (`>=5.7%` break-even at `₹299` cached), whereas `$19` internationally (`$17.10` net via Paddle [18]) breaks even at `~1.5%` conversion *(Confidence: High)*.
- **Use email (Resend / AWS SES) plus optional Web Push and Silent Bookmark Mode—not WhatsApp—as the default return channel, and build shared-phone Quick-Exit + App-PIN into the MVP.** While Meta WhatsApp utility/auth templates in India cost only `₹0.115 + 18% GST` [27], lock-screen previews on shared household phones in India create a severe privacy and outing hazard for women and users navigating breakups, faith shifts, inter-caste relationships, or queer/trans identity [9, 70] *(Confidence: High)*.
- **Use Razorpay for India (`INR` / UPI Intent & QR) and Paddle (Merchant of Record) for the US, EU (`iDEAL | Wero`, `PayPal`, `SEPA`), and UK.** Stripe India remains invite-only and lacks self-serve domestic UPI onboarding [17], whereas Razorpay provides native UPI/cards at `2.0% + GST` [16] and Paddle (`5% + $0.50`) natively supports Dutch `iDEAL | Wero`, German `PayPal`, Apple Pay, and cards while absorbing EU OSS VAT, UK VAT, and 45+ US state sales-tax filings [18, 92] *(Confidence: High)*.
- **Keep solo-founder operations under 3 hours/week and defer SOC 2 Type II / ISO 27001 until B2B revenue justifies `$10k–$25k/year`.** Automate CI gates (Biome 2.x + ESLint boundary rules, Vitest, Playwright, Promptfoo, CodeQL, OSV-Scanner), pin LLM snapshots behind `src/lib/config.ts`, run quarterly backup-and-shred drills, maintain 6-hour CERT-In / 72-hour DPBI+GDPR / 60-day FTC HBNR runbooks, and never place `/paused` crisis helplines behind auth, rate limits, or anti-bot challenges [31–33, 44, 47, 49, 80] *(Confidence: High)*.

---

## 1. Platform decision matrix and recommended sequence

### 1.1 Evidence: Mobile OS share, hardware constraints, WebKit limits, and store policies

**Mobile OS share by target market (`REPORTED`, October 2026, StatCounter Global Stats web-traffic panel) [1–8]:**

| Market | Android share | iOS share | Other | Primary implication for Spiral |
|---|---|---|---|---|
| **India (`IN`)** [1] | `94.84%` | `5.10%` | `0.06%` | Android/Chrome dominates; iOS-first misses ~95% of Indian users. |
| **United States (`US`)** [2] | `48.02%` | `51.96%` | `0.02%` | Near-even split, slight iOS majority; Safari/WebKit parity is mandatory. |
| **Europe aggregate (`EU+UK`)** [3] | `63.67%` | `36.32%` | `0.01%` | Android leads overall, but national splits diverge sharply across Western/Northern Europe. |
| **United Kingdom (`UK`)** [4] | `49.85%` | `50.14%` | `0.01%` | Near 50/50 split mirroring the US. |
| **Germany (`DE`)** [5] | `72.29%` | `27.70%` | `0.01%` | Strong Android majority; high privacy consciousness and strict *Heilkunde* rules [81]. |
| **Netherlands (`NL`)** [6] | `68.44%` | `31.55%` | `0.01%` | Two-thirds Android; high broadband, `iDEAL | Wero` dominance, and strong PWA readiness. |
| **France (`FR`)** [7] | `64.15%` | `35.83%` | `0.02%` | Two-thirds Android majority. |
| **Nordics (`SE` / `NO` / `DK`)** [8] | `44.40% / 48.25% / 32.92%` | `55.59% / 51.74% / 67.06%` | `<0.02%` | Strong iOS majority across Scandinavia, peaking at `67.06%` in Denmark. |

- **EVIDENCE (India device, connectivity, and inclusion realities):** Official Indian government survey data from MoSPI's *Comprehensive Modular Survey: Telecom* (NSS Report No. 593, 2025) reports household mobile access exceeding `94%` in rural and `96%` in urban India and `>95%` mobile internet use among ages `15–29`, but documents a persistent gender gap in personal smartphone ownership and digital autonomy, particularly among rural and lower-income women [9]. Entry-level Android devices in tier-2/tier-3 India (used heavily by students, government-exam aspirants, gig workers, and homemakers) commonly ship with `2–4 GB` RAM, budget MediaTek/Snapdragon chipsets, intermittent `4G` packet loss, and tight free storage; Google Play engineering benchmarks report roughly a `1%` drop in install conversion for every `6 MB` increase in APK/AAB download size [13, 15, 94]. **Evidence gap (Part C Rule 13):** No official public statistical breakdown of mobile OS share or private-device autonomy exists in India, the US, or Europe disaggregated by caste (Dalit/Adivasi/OBC), trans/non-binary/intersex or *hijra*/*kinnar* status, relationship form, or neurodivergence.
- **EVIDENCE (Cross-platform engine overhead — Flutter vs React Native/Expo vs Capacitor):** In release builds using Android App Bundles (`AAB` ABI splits), **Flutter** compiles Dart AOT alongside the C++ **Impeller** rendering engine (`REPORTED`/`ESTIMATED` `~5–10 MB` Play download, `~15–25 MB` universal APK), avoiding runtime shader-compilation jank on low-end GPUs, but draws custom non-OEM text inputs on a canvas (historically introducing subtle IME composition and screen-reader quirks on complex Indic scripts like Devanagari and Tamil) and uses **Dart**, preventing code sharing of TypeScript/Zod schemas with a Next.js backend [94]. **React Native / Expo** with the **New Architecture** (`JSI` + `Fabric` + `TurboModules` in C++ plus precompiled **Hermes** bytecode) produces `~9–18 MB` Play AAB downloads (`~20–35 MB` universal APK) while sharing `100%` of TypeScript types, Zod validators, and shared business logic with the web codebase [94]. **Capacitor** wraps web assets (`~6–12 MB`) inside the system `Android System WebView`, which avoids bundling a C++ engine but suffers Chromium version drift on unpatched budget Android 9–11 devices.
- **EVIDENCE (PWA storage and Web Push limits on iOS/WebKit):** WebKit's Intelligent Tracking Prevention (ITP) enforces a **7-day cap** on all client-side script-writable storage (`IndexedDB`, `localStorage`, `Cache API`, Service Worker registrations) for Safari tabs without user interaction [10]. Web Push on iOS/iPadOS (`16.4+`) works *only* after a user manually taps *Share -> Add to Home Screen* (`display: standalone`) and grants notification permission [11]. During the February 2024 iOS 17.4 EU Digital Markets Act (DMA) rollout, Apple briefly disabled Home Screen PWAs in the EU before reversing course under regulatory scrutiny—confirming Apple controls WebKit PWA viability as a single-vendor choke point [11, 12].
- **EVIDENCE (2025–2026 App-store fees, wrapper rules, AI disclosures, and statutory age-verification gates):**
  - **Google Play:** Personal developer accounts created after November 2023 must pass a mandatory **12 opted-in testers for 14 consecutive days** closed test before applying for production access (bypassed only via a D-U-N-S verified Organization account) [13]. Apps wrapped via Trusted Web Activity (TWA) using Digital Asset Links [15] that unlock digital features inside the app fall under Google Play's Payments Policy [14]: `15%` on the first `$1M/year` (`30%` above), or `~11%` under User Choice Billing in India (post-CCI order) and the EEA (`~4%` discount, offset by `~2%–3%` gateway fees). Mental-wellness and generative-AI apps face manual review under Google Play's **Health Apps declaration** and **AI-Generated Content policy** (requiring an in-app user reporting/flagging button on AI outputs) [13, 14].
  - **Apple App Store:** Guideline `4.2` (*Minimum Functionality*) routinely rejects thin WebView/Capacitor wrappers that repackage a website without native OS integration [12]. Guideline `1.4.1` (*Physical Harm*) subjects mental-wellness apps to heightened human review [12]. Crucially, Apple's **November 13, 2025 update to Guideline `5.1.2(i)`** explicitly requires native apps to disclose and obtain explicit user permission before sending personal data to third-party AI providers [12]. Under Guideline `3.1.1`, digital IAP incurs `15%` (Small Business Program `<$1M`) or `30%`; while post-*Epic* US court contempt orders (April 2025) permit fee-free external web checkout links on the US storefront and EU DMA entitlements allow regulated external links in the EEA, UK and Rest-of-World storefronts still restrict steering [12].
  - **US State App-Store Age Laws (`2026–2027`):** **Texas SB 2420** (*App Store Accountability Act*, 2026) and **Utah SB 142** require native app stores and distributed native apps—*not* open-web PWAs—to integrate store-level age-category and parental-consent APIs [82], adding native SDK maintenance overhead on Day 1.

### 1.2 Platform comparison matrix (all 7 options separated)

| Criterion | PWA (Next.js Web) | PWA in TWA (Google Play) | Cross-platform (Capacitor) | Cross-platform (Expo / React Native New Arch) | Cross-platform (Flutter + Impeller) | Native Android (Kotlin / Compose) | Native iOS (Swift / SwiftUI) |
|---|---|---|---|---|---|---|---|
| **Reach across IN / US / EU** | `100%` instant URL reach on all OSs [1–8] | `94.8%` IN, `48%` US, `64%` EU (Android only) [1–3] | Android + iOS (high iOS `4.2` rejection risk) [12] | Android + iOS from one TS codebase [94] | Android + iOS from one Dart codebase [94] | Android only (misses `52%` US, `50%` UK, `67%` DK) [2, 4, 8] | iOS only (misses `94.8%` IN, `72%` DE) [1, 5] |
| **Low-end Android size & RAM** | **Excellent:** `<150 KB` initial JS, `0 MB` store install | **Excellent:** `~2–3 MB` shell over Chrome Custom Tabs [15] | **Good:** `~6–12 MB`; system WebView drift on old phones | **Moderate:** `~9–18 MB` AAB (`20–35 MB` APK); JSI/Fabric + Hermes [94] | **Good:** `~5–10 MB` AAB (`15–25 MB` APK); Impeller AOT, custom text canvas [94] | **Best:** `~4–8 MB` AAB, lowest RAM footprint | N/A |
| **TypeScript / Zod sharing** | `100%` native monorepo | `100%` same web app | `100%` web UI + JS plugins | `100%` shared TS/Zod logic; native Fabric UI | `0%` (Dart requires duplicating schemas/OpenAPI codegen) | `0%` (Kotlin) | `0%` (Swift) |
| **Offline support** | SW caches UI shell; AI safety gate requires network; iOS 7d tab cap [10] | Same as Chrome PWA; persistent storage when installed | Native SQLite/FS immune to 7d ITP eviction | Full native SQLite / `expo-secure-store` | Full native SQLite / Keystore | Full Room / DataStore | Full SwiftData / Keychain |
| **Push notifications** | Android Chrome: 1-tap; iOS `16.4+`: requires Add-to-Home-Screen [11] | Native Play install enables web/FCM push cleanly | Native FCM + APNs via plugin | Native FCM + APNs (`expo-notifications`) | Native FCM + APNs | Native FCM | Native APNs |
| **Store discoverability** | None (SEO, word-of-mouth, privacy silhouettes) | Google Play search presence | Play + App Store (if `4.2` passes) | Full Play + App Store presence | Full Play + App Store presence | Full Google Play presence | Full App Store presence |
| **Payment fees** | **Lowest:** `2.36%` Razorpay (IN) [16]; `5% + $0.50` Paddle (Global) [18] | `11%–15%` Play Billing / UCB [14] | `15%–30%` Play & Apple IAP (0% US link) [12, 14] | `15%–30%` Play & Apple IAP (0% US link) [12, 14] | `15%–30%` Play & Apple IAP (0% US link) [12, 14] | `11%–15%` Play Billing / UCB [14] | `15%–30%` Apple IAP (0% US link) [12] |
| **Store policy & legal gate risk** | **Zero gatekeeper delay;** instant safety hotfixes; exempt from TX `SB 2420` store APIs [82] | **Medium:** 12-tester/14d rule + Health/AI flags + TX age API [13, 82] | **High on iOS:** `4.2` wrapper + `1.4.1` + `5.1.2(i)` AI modal [12] | **Medium–High:** `1.4.1` + `5.1.2(i)` + Play Health + TX age API [12, 13, 82] | **Medium–High:** same store review gates + Indic canvas a11y testing | **Medium:** Play Health + 14d test + TX age API [13, 82] | **High:** `1.4.1` + `5.1.2(i)` + strict privacy review [12] |
| **Solo-founder effort** | **`1.0×` (Baseline):** 1 codebase, instant deploy | **`1.15×`:** Bubblewrap + Play Digital Goods API | **`1.4×`:** native build pipelines + store appeals | **`2.0×`:** native navigation + EAS builds + 2 stores | **`2.4×`:** second language (Dart) + 2 stores | **`2.2×`:** second stack (Kotlin) alongside web | **`2.5×`:** Mac + Xcode + Swift alongside web |

### 1.3 Inference, shared-device inclusion, and recommended sequence

- **INFERENCE:** Spiral's core loop is five 15-minute text sessions separated by server-enforced `>=10-hour` overnight gaps, then it ends. Unlike daily habit trackers, users do not want to download a `20–35 MB` binary for a finite 5-day inquiry. Crucially, under **Part C Rule 13 (Inclusion)**, on shared family phones in India [9] or devices monitored by controlling partners/parents, installing a visible "mental wellness" app icon on the launcher or leaving an app in the OS app-switcher can endanger women, queer/trans/*hijra*/*kinnar* adults, or inter-caste/inter-faith partners—whereas a browser tab with neutral title (`"Notes"` / `"Spiral"`), **Quick-Exit** (`<100 ms` `window.location.replace('https://www.google.com')` + `sessionStorage.clear()`), an optional **App-PIN** screen-blur lock on `visibilitychange`, and **zero plaintext `IndexedDB`/`localStorage` draft caching** on shared devices is markedly safer. Furthermore, because every answer requires live server-side safety screening before advancing, offline session completion is unsafe by design, and Safari's 7-day client storage eviction [10] is completely neutralized when session state lives in regional PostgreSQL with `HttpOnly` server cookies (`Max-Age` managed server-side).
- **RECOMMENDATION (3-phase platform sequence):**
  1. **Phase 1 (Launch — India, then US/EU/UK pilot, `0–50k` MAU): Responsive PWA only.** Target `<150 KB` gzipped initial JS, `HttpOnly` server cookies (defeating Safari ITP 7-day eviction [10]), email + **Silent Bookmark Mode** as primary return channels, optional Web Push on Android/iOS Home Screen [11], Quick-Exit + optional App-PIN, and instant server-side safety/prompt hotfixes. Include the pre-Day-1 third-party AI processing disclosure from Day 1 so the UX is already Apple `5.1.2(i)`-compliant [12].
  2. **Phase 2 (Post-incorporation & PMF in India, `~50k+` MAU): Google Play via TWA** under a D-U-N-S Organization Developer Account (bypassing the 12-tester/14-day personal-account gate [13]), using India User Choice Billing (`~11%` [14]) *only* if Google Play search acquisition justifies the fee delta over `2.36%` web UPI [16].
  3. **Phase 3 (Scale in US, UK & Nordics, `>100k` MAU): Expo (React Native New Architecture + Hermes)** universal client—chosen over Flutter specifically to share `100%` of TypeScript/Zod contracts and native OS accessible text inputs across Devanagari, Tamil, and Latin scripts [94]—adding native APNs/FCM push, biometric Passkey polish, and fee-free US external-link web checkout [12].

---

## 2. Stack options matrix and recommendation

### 2.1 Frontend, backend runtime, and concrete API design (Question 2)

- **EVIDENCE:** Next.js (App Router) supports React Server Components, Server Actions, and explicit HTTP Route Handlers (`src/app/api/*/route.ts`) on V8 Edge isolates or Node.js runtimes. In March 2025, `CVE-2025-29927` (`CVSS 9.1`, `GHSA-f82v-jwr5-mffw`) allowed unauthenticated attackers to bypass `middleware.ts` completely in Next.js `<14.2.25` and `<15.2.3` via a crafted `x-middleware-subrequest` header [19]. Additionally, V8 Edge isolates restrict native Node `crypto`/TCP connection pooling and execute at CDN PoPs that can sit thousands of kilometres from a regional Postgres instance, multiplying sequential SQL round-trip latency.
- **INFERENCE:** Server Actions compile to framework-coupled POST RPCs with opaque error envelopes that cannot cleanly serve a Phase 3 Expo mobile client, verify raw HMAC webhook bodies, or return standard HTTP semantics (`423 Locked`, `429 Too Many Requests`, `Retry-After`). Running explicit versioned Route Handlers on **Node.js 22 LTS** co-located in the exact same cloud region (`asia-south1` / `europe-west3`) as KMS, Vertex AI, and Postgres gives `<3 ms` intra-region networking, native `node:crypto` AES-256-GCM hardware acceleration (`AES-NI`), and clean OpenAPI/Zod parity.

| Option | Strengths | Weaknesses for Spiral | Verdict |
|---|---|---|---|
| **Next.js 15+ (App Router, Node.js 22 LTS runtime, explicit Route Handlers)** | Single TypeScript repo; matches prototype familiarity; full `node:crypto`, GCP KMS, `@google/genai`, and Supavisor TCP pooling; standalone Docker output | Requires strict defense-in-depth inside every handler (never middleware-only auth [19]) | **Recommended** |
| **Next.js (Edge runtime + Server Actions)** | Fast global cold starts for static headers | Breaks persistent TCP Postgres pooling; cross-region DB RTT penalty; opaque RPC contracts unfit for webhooks & future Expo app | **Reject for API routes** |
| **SvelteKit / Astro + Hono API** | Smaller client JS bundles (`~30–50 KB`); clean Hono OpenAPI types | Smaller AI-coding-agent training corpus than Next.js/React; rewrite friction from existing Next.js prototype | **Strong runner-up** |
| **Separate SPA (Vite) + Fastify / Go backend** | Hard physical separation of UI and API | Doubles CI/CD, CORS, CSRF, and cookie-domain plumbing for a solo founder | **Reject at v4 launch** |

**Concrete v4 HTTP API specification (`/api/v1/*`, JSON + RFC 9457 Problem Details [74]):**
- **Contract & error standard:** Every request body, query param, and response payload is validated by shared **Zod** schemas (`packages/contracts` or `src/contracts/*`). All non-`2xx` responses return `Content-Type: application/problem+json` per **RFC 9457** [74] (`{ type, title, status, code, detail, instance, retryAfterSeconds? }`)—never leaking stack traces, SQL table names, or raw model errors.
- **Network resilience & idempotency for flaky mobile `4G`:** Every state-mutating client call (`POST /api/v1/journeys/{id}/turns`, `POST /api/v1/journeys/{id}/synthesis`, `POST /api/v1/payments/checkout`) requires an `Idempotency-Key: <UUIDv4>` header cached in Upstash Redis (`TTL = 24h`) keyed by `(person_id, route, idempotency_key)` so double-taps on high-packet-loss Indian `4G` never double-bill tokens or advance two questions at once.
- **Core endpoint inventory:**
  - `POST /api/v1/auth/anonymous` -> Mints `18+` attested anonymous `person_id` + `__Host-spiral_session` cookie (requires Turnstile or accessibility fallback).
  - `POST /api/v1/auth/otp/request` & `POST /api/v1/auth/otp/verify` -> Scanner-safe POST token/6-digit OTP verification upgrading `person_id` in-place; `POST /api/v1/auth/passkey/*` -> W3C WebAuthn registration/assertion [77].
  - `POST /api/v1/consents` -> Appends immutable GDPR Art. 9(2)(a) / DPDP / third-party AI processing consent record [33, 78].
  - `POST /api/v1/journeys` & `GET /api/v1/journeys/{id}` -> Creates or resumes journey; if `NOW() < next_unlock_at`, returns **`423 Locked`** with `{ unlockWindowLabel: "Opens tomorrow morning" }` (deliberately omitting anxious second-by-second countdowns).
  - `POST /api/v1/journeys/{id}/turns` -> Runs fail-closed safety screen -> IDK state machine -> AEAD encrypts answer -> generates L3 adaptive question or `<40w` Bridge.
  - `POST /api/v1/journeys/{id}/synthesis` & `GET /api/v1/journeys/{id}/synthesis/stream` -> Dispatches Day 5 Pattern Map + 500–800w Synthesis via **Server-Sent Events (`SSE`) with automatic JSON polling fallback** (`GET .../synthesis/status`) so dropped mobile TCP sockets never lose a completed `$0.18` synthesis.
  - `POST /api/v1/webhooks/razorpay` & `POST /api/v1/webhooks/paddle` -> Raw-body (`req.text()`) HMAC-verified, DB-idempotent entitlement webhooks.
  - `DELETE /api/v1/me` -> Step-up authenticated **1-tap crypto-shredding** (`DELETE person_keys` + cascade `persons`, returning signed `ShredReceipt`).
  - `GET /paused` & `GET /api/v1/helplines?country=IN` -> Public, unauthenticated, unthrottled, edge-cached crisis resources (`Cache-Control: public, max-age=3600`).

### 2.2 Database, data residency (DPDP, GDPR, US Health Privacy), and PITR (Question 3)

- **EVIDENCE (Regulatory residency & sensitive health/belief data across IN, EU/UK, US):**
  - **India — DPDP Act 2023, DPDP Rules 2025 (`G.S.R. 846(E)`), & CERT-In:** Section 16 of the DPDP Act 2023 adopts a negative-list cross-border model (transfers permitted unless restricted by Central Government gazette notification, alongside RBI domestic payment-data localisation) [31]. MeitY's **DPDP Rules, 2025 (`G.S.R. 846(E)`, notified November 13, 2025)** establish Consent Manager registration from **November 13, 2026** and full substantive compliance by **May 13, 2027** (requiring itemised notices accessible in English plus 22 Eighth Schedule languages, verifiable `18+` gating with `₹200 crore` penalties under Sec. 9 for child-data breaches, and up to `₹250 crore` under Sec. 8(5) for security-safeguard failures) [31, 78]. Simultaneously, CERT-In's April 2022 Directions mandate retaining non-content ICT/security logs **within India for 180 days** [32]. Hosting Indian users in Mumbai (`ap-south-1` / `asia-south1`) cuts DB RTT (`10–25 ms` vs `180 ms` to US) and insulates Spiral against future Section 16 negative-list or Significant Data Fiduciary localisation rules [31, 78].
  - **Europe & UK — GDPR Art. 9, CJEU Jurisprudence, & UK DUAA 2025:** **Challenge to Part A:** Part A notes Spiral is *"not therapy, counselling, coaching, [or] diagnosis."* Under **CJEU Grand Chamber judgments** in *OT v Vyriausioji* (`C-184/20`) and *Meta Platforms v Bundeskartellamt* (`C-252/21`), any personal data from which health status, religious/philosophical beliefs, or sex life/sexual orientation can be deduced via intellectual comparison or AI inference constitutes **GDPR Article 9(1) Special Category Data** regardless of whether the controller labels the product clinical [33, 79]. UK's *Data (Use and Access) Act 2025* preserves this explicit-consent firewall for special-category automated processing. Processing therefore requires standalone **Art. 9(2)(a) explicit consent**, a pre-launch **Art. 35 DPIA**, and—while EU->US transfers to certified vendors are lawful under the EU–US Data Privacy Framework [34]—hosting European/UK records natively in Frankfurt (`eu-central-1` / `europe-west3`) eliminates *Schrems III* transfer exposure altogether.
  - **United States — FTC HBNR & State Consumer Health Laws (`WA MHMDA`):** Under the FTC's revised **Health Breach Notification Rule (`16 CFR Part 318`, effective July 29, 2024)** and **Washington's My Health My Data Act (`RCW 19.373`)** (carrying a private right of action), wellness apps collecting mental/emotional transition reflections are governed as consumer health data controllers—requiring affirmative opt-in consent, a standalone Consumer Health Data Privacy Policy, and **zero third-party advertising pixels** [80].
  - **Migrant & diaspora roaming rule (Part C Rule 13):** Pin `persons.home_region` (`in` or `eu`) at account creation based on explicit country selection, storing it inside a region-routing cookie (`spiral_region=in|eu`) so an Indian student migrating to the Netherlands or travelling on a work visa continues reaching their home shard seamlessly (with an authenticated *"Migrate my archive region"* tool if they relocate permanently).

- **EVIDENCE (Database platforms verified late 2026):**
  - **Supabase (Managed PostgreSQL on AWS):** Native regions in both **Mumbai (`ap-south-1`)** and **Frankfurt (`eu-central-1`)** (plus `us-east-1`). Pro plan is `$25/month` per org (includes `$10` compute credit covering 1 Micro instance, `100k` Auth MAU, `8 GB` disk, 7-day daily backups); 1-second **Point-in-Time Recovery (PITR)** is `+$100/month` per project (7-day window) [20]. Supports Row-Level Security (RLS), Supavisor connection pooling, `pg_cron`, foreign keys, and transactional `ON DELETE CASCADE`.
  - **Cloud Firestore (prototype DB):** Native Mumbai (`asia-south1`) and Frankfurt (`europe-west3`); 7-day PITR is `$0.15/GB-month` [22]. Lacks SQL joins, check constraints, and cross-subcollection transactions across 7+ nested entities.
  - **Neon (Serverless PostgreSQL on AWS):** Launch compute at `$0.106/CU-hour` and `$0.35/GB-month` storage with instant copy-on-write branching and built-in PITR [21]. **Verified November 2026 region check:** Neon offers Frankfurt (`aws-eu-central-1`), London (`aws-eu-west-2`), and US regions, **but still lacks a native Mumbai (`ap-south-1`) region**—routing Indian traffic to Singapore (`aws-ap-southeast-1`, adding `45–75 ms` RTT per SQL query and storing live Indian DB disks outside India) [21].
  - **AWS RDS for PostgreSQL:** Native `ap-south-1` and `eu-central-1` with 1–35 day PITR included up to provisioned storage, but lacks integrated Auth/RLS helpers and requires VPC + Multi-AZ NAT Gateways (`+$32–$65/month` idle networking per region) plus RDS Proxy (`+$22/month`).

| Criterion | Supabase (Postgres) [20] | Cloud Firestore [22] | Neon (Serverless Postgres) [21] | AWS RDS (Postgres) |
|---|---|---|---|---|
| **Person-rooted multi-year schema fit** | **Best:** strict FKs, `ON DELETE CASCADE`, relational quote/day joins, RLS | **Weak:** deep subcollections, no joins, brittle fan-out deletes | **Best:** full PostgreSQL + instant CI branches | **Best:** full PostgreSQL |
| **Mumbai + Frankfurt native regions** | **Yes** (`ap-south-1` + `eu-central-1`) | **Yes** (`asia-south1` + `europe-west3`) | Frankfurt yes; **no Mumbai** (Singapore `ap-southeast-1` closest) | **Yes** (`ap-south-1` + `eu-central-1`) |
| **Backups & PITR** | Daily on Pro; 1s PITR `+$100/mo/project` | 7-day PITR `$0.15/GB-mo` | Instant PITR history window built into storage | Automated 1–35d PITR included |
| **Est. DB-only cost (`1k / 10k / 100k / 1M` MAU, 2 regions)** | `$35 / $245 / $450 / $1,930` *(incl. PITR from 10k)* | `$5 / $25 / $190 / $1,850` | `$15 / $65 / $310 / $1,650` | `$70 / $160 / $540 / $2,100` *(+VPC/NAT)* |
| **Solo-founder ops burden** | **Low** (Auth, Cron, Supavisor, CLI migrations integrated) | Low initially, high relational-integrity pain later | Low (pair with Better Auth, but fails IN residency) | **High** (VPC, IAM, RDS Proxy, bastions) |

- **RECOMMENDATION:** Migrate from Firestore to **two isolated regional Supabase PostgreSQL projects** (`spiral-in` in `ap-south-1` Mumbai for India; `spiral-eu` in `eu-central-1` Frankfurt for EU/UK/US at launch, adding a third `us-east-1` project when US traffic exceeds `25k` MAU). Keep RLS enabled (`FORCE ROW LEVEL SECURITY`) on every table as defense-in-depth, while executing application mutations from server Route Handlers.

### 2.3 Hosting and background job scheduling (Question 4)

**Compute hosting matrix [23]:**

| Platform | Mumbai & EU regions | Cold starts (Node.js 22) | Pricing mechanics [23] | Solo-founder trade-off |
|---|---|---|---|---|
| **Google Cloud Run (`output: "standalone"`)** [23] | **Yes:** `asia-south1` (Mumbai) + `europe-west3` (Frankfurt) | `~400–900 ms` from zero; `0 ms` with `min-instances=1` | Request-scoped CPU/RAM billing (`2M` req/mo free); hard GCP budget caps & pub/sub kill-switches | **Recommended:** co-locates in Mumbai & Frankfurt next to Vertex AI and Cloud KMS; zero bandwidth shock |
| **Vercel (Pro + Fluid Compute)** [23] | Edge global; Functions in `bom1` & `fra1` | `~150–400 ms` | `$20/mo` base + Active CPU (`$0.128/vCPU-h`) + memory + egress | Best PR preview DX, but cross-cloud TLS hop to GCP Vertex AI & KMS on every turn |
| **Fly.io (Machines)** | `bom` (Mumbai) + `fra` (Frankfurt) | `~300–600 ms` auto-start | Per-second Firecracker micro-VM (`~$5–$15/mo` small) | Strong regional control, more manual Docker/networking ops than Cloud Run |
| **Render** | Frankfurt & Singapore (**no Mumbai**) | Paid instances always-on | `$19–$25/mo` workspace + `$7–$25/instance` | Missing Mumbai region penalises primary Indian market |
| **AWS App Runner / ECS Fargate** | `ap-south-1` + `eu-central-1` | Always-on tasks | `~$25–$60/mo` baseline/region + ALB/NAT fees | Excessive IAM/VPC/ALB boilerplate for one founder |

**Background job & precise scheduling matrix (`10-hour` overnight unlock + `365-day` Anniversary emails) [20, 24, 25]:**

| Scheduler / Queue Option | Max scheduling delay | Timing resolution | Retries, backoff & DLQ | Regional data residency | Pricing (`1k` -> `1M` MAU) | Fit for Spiral |
|---|---|---|---|---|---|---|
| **Postgres `next_unlock_at` + Supabase Cron (`pg_cron` + `pg_net`)** [20] | **Unlimited** (timestamp in SQL column: `10h` or `10 years`) | `60 seconds` (1-min cron sweep) | Manual SQL retry columns unless paired with an HTTP queue | **100% inside regional Postgres** (`ap-south-1` / `eu-central-1`) | **`$0` extra** (included in Supabase Postgres) | **Recommended source of truth** for unlock state & Anniversary sweep |
| **Upstash QStash (HTTP Push Queue)** [24] | `7 days` (Free); **`1 year`** (Pay-As-You-Go) | `<1 second` | Built-in exponential retries, HMAC-signed callbacks, Dead-Letter Queue (DLQ), deduplication | EU (`eu-central-1`) & US regions; carries **zero user prose** (only `notification_job_id`) | `$0` (`1k/day` free); **`$1 / 100k` messages** (`~$50/mo` at `1M` MAU) | **Recommended delivery dispatcher** paired with `pg_cron` outbox |
| **Inngest (Durable Execution)** [25] | **`1 year`** (`step.sleep("10h")` / `step.sleepUntil`) | `~1 second` | Full step-level retries, replay UI, concurrency throttling | US/EU cloud (or self-hosted) | `$0` (`50k` runs/mo); `$75/mo` Pro (`1M+` runs `~$75–$250/mo`) | Excellent for multi-step AI workflows, pricier than `pg_cron + QStash` at mid-scale |
| **Google Cloud Tasks** | **`30 days` hard cap** | `<1 second` | Configurable retry backoff, rate-limit dispatch (`maxDispatchesPerSecond`), OIDC auth | Regional queues in `asia-south1` & `europe-west3` | `$0` (`1M` ops/mo free), then `$0.40 / 1M` ops | Great for `10h` unlock or Day 5 async synthesis, **cannot schedule 365d Anniversary alone** |
| **Raw DIY Node `setInterval` / in-memory timers** | Lost on container scale-to-zero / restart | N/A | None | In-process | `$0` | **Unsafe / Reject** on serverless Cloud Run |

- **RECOMMENDATION:** Store `next_unlock_at` (computed as `GREATEST(completed_at + interval '10 hours', next_local_0600)` so midnight sessions unlock calmly the next morning after sleep rather than at `10:00 AM` via an anxious countdown) and `anniversary_send_on` inside regional PostgreSQL as the single source of truth. Run a 1-minute `pg_cron` transactional outbox sweep on `idx_journeys_unlock` that enqueues zero-PII `job_id` dispatches to **Upstash QStash** (or regional **Cloud Tasks**), giving exact-once idempotent email/push delivery with exponential retries and DLQ visibility for `<$10/month` up to `100k` MAU [20, 24].

### 2.4 Authentication, Email/Notifications, and Payments (Questions 5, 10, 11)

#### Authentication flows, India OTP economics, and all 4 Auth Providers compared (Question 5)
- **EVIDENCE & INFERENCE (Auth flows):**
  1. **Anonymous-first -> seamless in-place upgrade:** Adults pass a neutral `18+` birth month/year gate and begin Day 1 via an anonymous person session (`signInAnonymously()` or server-minted `__Host-spiral_session` bound to `person_id`), then attach an email or Passkey before the Day 1 Bridge lock to receive their overnight unlock notice. Upgrading updates the identity record **in-place**, keeping `person_id` and its `DEK` unchanged.
  2. **Magic links — defeating the corporate email-scanner trap:** Enterprise and consumer link pre-fetchers (Microsoft Defender Safe Links, Proofpoint, corporate gateways) issue automated `HEAD`/`GET` requests to URLs in incoming emails, burning single-use magic links before the human clicks. **Mandatory fix:** Embed a **6-digit OTP** inside the same email *and* make the magic-link URL render an inert landing page that exchanges `token_hash` only upon an explicit client `POST` button click (*"Continue to Spiral"*).
  3. **Passkeys (W3C WebAuthn Level 3 / FIDO2 & NIST SP 800-63B-4) [75, 77]:** Offer synced Passkeys (Google Password Manager on Android 9+, iCloud Keychain on iOS 16+) as a 1-tap phishing-resistant upgrade after Day 1. Per NIST SP 800-63B-4 (July 2025) sync-fabric and device-loss guidance [75], always retain email OTP recovery alongside Passkeys because budget Android factory resets or lost SIMs/phones in India can orphan device-bound credentials, and warn users *never* to register a Passkey on a shared household device.
  4. **SMS vs WhatsApp OTP in India (`COSTS`, `DLT`, & `ETHICS`):** Domestic Indian SMS OTP requires mandatory **TRAI DLT Principal Entity + Header + Content Template + PE-TM chain registration** (`REPORTED` `₹5,900` incl. GST annual DLT fee across Indian telcos, 3–7 days approval) plus `~₹0.18–₹0.25/SMS` (`$0.0022–$0.0030`) via domestic gateways like MSG91 (vs `$0.04–$0.08/SMS` via unoptimized international routes). Meta's WhatsApp Business Platform prices Authentication and Utility templates in India at **`₹0.115` per delivered message + `18%` GST (`~₹0.136` / `$0.0016`)** (`REPORTED`, 2026 India rate card; MSG91 0% markup, Gupshup `+$0.001/msg`) [27]. **Ethical red flag:** On shared household phones in India [9], unexpected SMS/WhatsApp OTPs or sender headers can expose a user; keep **Email OTP + Passkeys** primary (`$0` marginal OTP fee) and offer WhatsApp strictly as an explicit user-initiated opt-in.
  5. **Session security:** `__Host-spiral_session` (`HttpOnly; Secure; SameSite=Lax; Path=/`), 15-minute access tokens + rotating refresh tokens with reuse-family revocation, and step-up OTP/Passkey re-authentication before `DELETE /api/v1/me` (crypto-shredding) or JSON/PDF archive export.

**Authentication provider comparison matrix (all 4 prompt options + Better Auth alignment) [20, 26, 88, 89]:**

| Criterion | Supabase Auth [20] | Auth.js / Better Auth (Merged OSS Ecosystem) [89] | Clerk [26] | Firebase Auth / Identity Platform [88] |
|---|---|---|---|---|
| **Architectural model** | Managed GoTrue service co-located inside each regional Supabase project | Self-hosted TypeScript library writing directly to your regional Postgres (`Auth.js` aligned into `Better Auth`) [89] | Managed third-party SaaS IDP with hosted React components | Managed Google Cloud / Firebase BaaS identity |
| **Mumbai & Frankfurt data residency** | **Yes:** `auth.users` lives natively inside `ap-south-1` (IN) and `eu-central-1` (EU) | **Yes:** `100%` stored inside your regional `ap-south-1` and `eu-central-1` Postgres tables | **Weak for IN:** Primary user directory hosted on Clerk's US/global cloud | Multi-region GCP, **not** cleanly isolated per regional Postgres DB without separate GCP projects |
| **Anonymous -> Registered in-place upgrade** | Native (`signInAnonymously()` -> `updateUser({ email })` keeps UUID) | Native plugin (`anonymous()` + `passkey()` + `emailOTP()` keeps `user.id`) [89] | Requires custom session-claim migration logic | Native (`linkWithCredential` keeps `uid`), tightly coupled to Firebase SDKs |
| **Passkeys (WebAuthn) support** | MFA/WebAuthn supported (Pro/config) | First-class `@better-auth/passkey` (`SimpleWebAuthn` under the hood) at `$0` [89] | Paid add-on / higher tier features | Partial / custom OIDC or Identity Platform |
| **Pricing at `1k / 10k / 100k / 1M` MAU** | `$0 / $0 / $0` (incl. in `$25` Pro) / **`$2,925/mo`** (`$0.00325/MAU` >100k) [20] | **`$0 / $0 / $0 / $0`** (`$0/MAU` MIT open-source; DB rows cost pennies) [89] | `$0` (up to `50k` MRU) / `$25` / **`~$1,025/mo`** / **`~$19,000/mo`** (`~$0.02/MRU` + add-ons) [26] | `$0 / $0` (up to `50k` MAU) / **`$275/mo`** (`$0.0055/MAU` 50k–100k) / **`~$4,100/mo`** [88] |
| **Verdict for Spiral** | **Recommended Phase 1–2** (zero extra setup, regional by default) | **Recommended Phase 1 or >100k MAU** (eliminates `$2.9k+/mo` MAU tax; `Auth.js` teams should pick `Better Auth` for new builds [89]) | **Reject** (severe MAU overage cost + US identity residency) | **Reject** (splits Auth into Firebase while relational data lives in Supabase Postgres) |

#### Email, WhatsApp, and Web Push notification matrix (Question 10)

| Channel & Provider | Role in Spiral | 2026 Pricing (`REPORTED`) [27–30] | Data Residency & Privacy Controls | Deliverability & Regulatory Rules |
|---|---|---|---|---|
| **Resend** [28] | Primary email (`0–50k` MAU): OTP, 10h unlock, receipts | `$0` (`3k/mo`), `$20/mo` (`50k`), `$90/mo` (`100k`) | EU (`eu-west-1`) & US sending regions; disable open/click tracking via API (`open_tracking: false, click_tracking: false`) | React Email TS templates; custom SPF, 2048-bit DKIM, DMARC, `List-Unsubscribe-Post` |
| **Postmark** [29] | High-inbox-placement alternative / OTP failover | `$15/mo` (`10k`), `$55/mo` (`50k`), `$115/mo` (`125k`) | Dedicated transactional IP streams (strictly bans bulk promo) | Industry-leading inbox speed (`<5s` OTP delivery); zero-pixel mode configurable |
| **Amazon SES** [30] | High-scale primary (`>100k–1M` MAU) behind `EmailPort` | **`$0.10 / 1,000` emails** (`$50/mo` for `500k`; `$500/mo` for `5M`) | **Native Mumbai (`ap-south-1`) & Frankfurt (`eu-central-1`)** endpoints! | Requires sandbox exit approval, bounce/complaint SNS webhooks (`<0.1%` spam cap) |
| **Meta WhatsApp Cloud API (Direct or via MSG91 / Gupshup)** [27] | **Opt-in only** India 10h unlock nudge (never default!) | India Utility/Auth: **`₹0.115 + 18% GST` (`~₹0.136` / `$0.0016`)**; MSG91 `0%` markup; Gupshup `+$0.001/msg` [27] | Meta Cloud graph processing; **high shared-phone lock-screen outing risk** [9] | Pre-approved Meta Utility template required; neutral copy only (*"Your saved note is ready"*); 1-tap `STOP` opt-out |
| **Web Push (`web-push` VAPID)** [11] | Opt-in browser push (Android 1-tap; iOS Home Screen) | **`$0`** (direct FCM / Mozilla / Apple Web Push endpoints) | Zero prose in push payload (service worker displays static generic string!) | Avoids leaking content even to FCM/APNs push relays |

- **RECOMMENDATION:** Implement a clean `EmailPort` adapter starting on **Resend** (EU region) or **AWS SES** (`ap-south-1` Mumbai + `eu-central-1` Frankfurt) with **open-tracking pixels and click-wrapping hard-disabled**, strict `SPF` + `2048-bit DKIM` + `DMARC` (`v=DMARC1; p=reject; adkim=s; aspf=s`), subdomain separation (`auth.spiral...` for OTPs vs `notify.spiral...` for unlock/Anniversary notices), **Silent Bookmark Mode** (*"Don't message me—I'll check back tomorrow"* for users on monitored phones), and authenticated-only Anniversary viewing.

#### Payments integration: Razorpay, Stripe, and Paddle compared across markets (Question 11)

- **EVIDENCE:** Domestic payment habits diverge sharply by market: **UPI** accounts for `>80%` of retail digital payment volume in India (`Razorpay` `2.0% + 18% GST = 2.36%` effective [16], while `Stripe India` remains invite-only without standard self-serve domestic UPI [17]); in the **Netherlands**, **`iDEAL | Wero`** powers `~70%` of online checkouts; in **Germany**, **`PayPal`** and SEPA/cards dominate; in the **UK** and **US**, cards, **Apple Pay**, and **Google Pay** lead [92]. **Paddle** (`5% + $0.50` as Merchant of Record) natively supports **Apple Pay, Google Pay, Cards, PayPal, Dutch `iDEAL | Wero`, Belgian Bancontact, and Polish BLIK** out of the box while filing EU OSS VAT (`19%` DE, `21%` NL, `20%` FR), UK VAT (`20%`), and 45+ US state digital sales taxes on Spiral's behalf [18, 92].

| Criterion | Razorpay (India Gateway) [16] | Paddle Billing (Global Merchant of Record) [18, 92] | Stripe Billing / Checkout (Direct Gateway) [17] |
|---|---|---|---|
| **Best market fit** | **India (`INR`)** | **US, EU (`NL`, `DE`, `FR`, Nordics), UK, Diaspora (`USD`/`EUR`/`GBP`)** | Phase 3+ direct US/EU gateway *only* after finance ops mature |
| **Local payment methods** | **UPI Intent, UPI QR**, RuPay, domestic cards, Netbanking | **Cards, Apple Pay, Google Pay, `iDEAL | Wero` (NL), `PayPal` (DE/EU/US)**, Bancontact [92] | Cards, Apple Pay, Google Pay, iDEAL, SEPA, Link (**India invite-only** [17]) |
| **Effective transaction fee** | **`2.36%`** (`2.0% + 18% GST` on fee) [16] | **`5.0% + $0.50`** (`$1.45` on `$19` = `7.6%` all-in) [18] | `2.9% + $0.30` US / `1.5% + €0.25` EEA (`+0.5%` Stripe Tax + manual VAT/state tax filings!) |
| **Tax & VAT/GST compliance** | Founder issues Indian GST invoice once `>₹20L` turnover | **Zero founder tax filings:** Paddle is statutory seller for EU OSS VAT, UK VAT & US state nexus [18] | **Founder is statutory seller:** must register & file EU OSS VAT, UK HMRC VAT & US state sales taxes |
| **Webhook signature verification** | `X-Razorpay-Signature`: `HMAC-SHA256(rawBody, webhookSecret)` using `crypto.timingSafeEqual` | `Paddle-Signature` (`ts=...;h1=...`): `HMAC-SHA256(ts + ":" + rawBody, secret)` + **`<=300s` replay check** | `Stripe-Signature` (`t=...,v1=...`): `HMAC-SHA256(t + "." + rawBody, whsec)` + `<=300s` replay check |
| **Refunds & disputes** | Instant Refund API (`POST /v1/payments/{id}/refund`); `refund.processed` webhook | MoR handles chargebacks & consumer tax credit notes; `adjustment.updated` webhook | `charge.refunded` & `charge.dispute.created` ($15 dispute fee on direct merchant) |

- **RECOMMENDATION:** Route `IN` checkouts to **Razorpay** (`UPI Intent` on mobile web + `UPI QR` on desktop, neutral billing descriptor) and all non-India checkouts (`$19` / `€19` / `£15`) to **Paddle Billing** behind a unified `PaymentGatewayPort` interface (keeping a `StripeAdapter` stub ready if direct processing is ever desired past `$1M` ARR). Enforce exact-once webhook idempotency via `PRIMARY KEY (provider, provider_event_id)` in `webhook_events` inside the same SQL transaction that updates the `entitlements` state machine (`pending -> active -> refunded | disputed`), honour an **unconditional 14-day 1-click refund** globally, **drop Part A's gated "final hardest question"** (so the free Day 5 synthesis is cognitively complete and dark-pattern-free), and enforce server-side `403` paywall suppression whenever `journey.safety_state != 'none'`.

---

## 3. Reference architecture (Mermaid) with each module's responsibilities and interfaces

Spiral v4 is a strictly bounded **Modular Monolith** inside a single TypeScript repository (`src/modules/*`). Direct SQL joins or private-file imports across module boundaries are blocked at compile/lint time; modules communicate exclusively via typed internal service interfaces.

### 3.1 System and module boundary diagram

```mermaid
flowchart TB
  subgraph Clients["Client Surfaces (Phase 1 PWA -> Phase 2 Play TWA -> Phase 3 Expo)"]
    PWA["Responsive PWA (<150 KB JS, Quick-Exit, App-PIN, Zero Plaintext IndexedDB)"]
  end

  subgraph Edge["Edge & Perimeter (Cloudflare)"]
    WAF["Cloudflare WAF + TLS 1.3 + Non-Interactive Turnstile (Bypassed on /paused)"]
  end

  subgraph RegionalCompute["Google Cloud Run Regional Monolith (asia-south1 Mumbai | europe-west3 Frankfurt, Node.js 22 LTS)"]
    API["Versioned Route Handlers (/api/v1/* + RFC 9457 + Idempotency-Key)"]
    M1["1. identity-consent (Auth, 18+ Gate, Art.9/DPDP Consent, Crypto-Shred)"]
    M2["2. journey-engine (5-Day FSM, >=10h Overnight Gap, IDK Escalation)"]
    M3["3. question-bank (Immutable L1/L2 QIDs, Safety Tiers, Locales)"]
    M4["4. safety (Fail-Closed Lexicon + Fast/Deep Ensemble, Helplines)"]
    M5["5. ai-orchestration (Regional LLM Router, Zod Validation/Repair, Budgets)"]
    M6["6. bridge-synthesis (<40w Bridge, L3 Adaptive Q, Day 5 Dual-Culture Synthesis)"]
    M7["7. memory (Opt-In Cross-Journey Context & Annual Anniversary Sweep)"]
    M8["8. payments-entitlements (Razorpay IN + Paddle Global, HMAC Webhooks)"]
    M9["9. notifications (Outbox, Zero-Pixel Email, VAPID Push, Silent Mode)"]
    M10["10. analytics (Redacted Scalar Funnel Emitter, Zero User Text)"]
    M11["11. admin-review (Break-Glass Opt-In Safety Calibration & Kill-Switches)"]

    API --> M1
    API --> M2
    API --> M4
    API --> M6
    API --> M8
    M2 --> M3
    M2 --> M4
    M2 --> M6
    M2 --> M9
    M2 --> M10
    M4 --> M5
    M6 --> M5
    M6 --> M7
    M11 --> M4
  end

  subgraph DataCrypto["Regional Data & Backup-Proof Cryptographic Plane"]
    PG["Regional Supabase Postgres + RLS + Supavisor + pg_cron (ap-south-1 | eu-central-1)"]
    KR["Isolated Non-PITR Multi-AZ Key Registry (person_keys: wrapped_dek, key_epoch)"]
    KMS["GCP Cloud KMS Regional KEK (asia-south1 | europe-west3, Weekly Epoch Rotation)"]
  end

  subgraph External["Zero-Retention AI, Queues, Payments & Zero-Content Observability"]
    VAI["Vertex AI Regional ZDR (Gemini Flash-Lite + Gemini Pro, Prompt Cache)"]
    FB["Fallback LLM (Claude Sonnet 5.5 on Vertex EU/US)"]
    QS["Upstash QStash + Redis (Rate Limits, Idempotency, Retries/DLQ)"]
    PAY["Razorpay (INR/UPI) & Paddle MoR (USD/EUR/GBP, iDEAL|Wero, PayPal)"]
    MAIL["AWS SES (ap-south-1 / eu-central-1) & Resend (Zero Tracking Pixels)"]
    OBS["Sentry EU (Frankfurt) + PostHog Cloud EU (Cookieless Counters)"]
  end

  PWA -->|HTTPS TLS 1.3| WAF
  WAF --> API
  M1 --> PG
  M1 --> KR
  KR <-->|Wrap / Unwrap DEK| KMS
  M2 --> PG
  M4 --> PG
  M6 --> PG
  M7 --> PG
  M8 --> PG
  M9 --> PG
  M11 --> PG
  M5 -->|Primary Regional ZDR| VAI
  M5 -.->|429 / 503 Hot Failover| FB
  API --> QS
  M9 --> QS
  QS --> MAIL
  PAY -->|Signed HMAC Webhooks| M8
  M10 --> OBS
```

### 3.2 Answer submission, fail-closed safety, and 10-hour gap sequence

```mermaid
sequenceDiagram
  autonumber
  actor User as User (PWA)
  participant API as POST /api/v1/journeys/:id/turns
  participant ID as identity-consent + KMS Cache
  participant JE as journey-engine
  participant SAF as safety (Lexicon + Vertex ZDR)
  participant BS as bridge-synthesis + ai-orchestration
  participant DB as Regional Supabase Postgres
  participant QS as pg_cron + Upstash QStash

  User->>API: Submit answer + __Host- cookie + Idempotency-Key
  API->>ID: verifyRequest(req) & check Redis Idempotency-Key
  ID-->>API: AuthPrincipal(personId, region)
  API->>JE: checkJourneyUnlock(journeyId, serverNow())
  JE->>DB: SELECT status, next_unlock_at, safety_tier FROM journeys
  alt serverNow() < next_unlock_at
    JE-->>User: 423 Locked (RFC 9457: "Opens tomorrow morning")
  else Unlocked & Active
    API->>SAF: screenText(answerText, locale, entryPoint, safetyTier)
    par Deterministic Multilingual Lexicon (<3 ms)
      SAF->>SAF: Match EN/HI/Hinglish/TA/Tanglish/NL/DE crisis & minor cues
    and Structured Fast LLM Classifier (<=2500 ms budget)
      SAF->>SAF: Vertex Gemini Flash-Lite (ZDR) -> {level, confidence}
    end
    opt Uncertain confidence OR Lexicon hit without clear negation
      SAF->>SAF: Escalate to Deep LLM (Vertex Gemini Pro, +900 ms)
    end
    opt Classifier Timeout (>2.5s) or Upstream 5xx
      SAF->>SAF: FAIL-CLOSED -> force level = "concern" (never "none")
    end

    alt Verdict == "acute" (or <18 Minor Detected)
      SAF->>DB: INSERT safety_events; UPDATE journeys SET safety_state='acute', paywall_suppressed=true
      Note over SAF,DB: Raw acute answer set excluded_from_ai=true (or purged if <18)
      SAF-->>User: 200 OK { outcome: "paused", helplines: Tele-MANAS 14416 / 988, coolingHours: 72 }
    else Verdict == "none" OR "concern"
      ID->>ID: Unwrap per-person DEK (5m LRU cache or KMS Decrypt w/ AAD)
      JE->>JE: Evaluate IDK 3-step mode (Gentle if "concern" or Red/Amber)
      JE->>DB: INSERT answers (AES-256-GCM answer_ciphertext, AAD=person:answers:col:id)
      alt End of Day Session (Turn == Final Question)
        JE->>BS: createBridge(journeyId, day, decryptedSessionContext)
        BS->>BS: Generate <40w Bridge + Run Length/Advice/Label/Culture Guards (1x repair retry)
        BS->>DB: INSERT bridges (bridge_ciphertext); UPDATE journeys SET next_unlock_at = overnightRollover(>=10h)
        JE->>QS: Insert notification_jobs outbox (dispatch at next_unlock_at + jitter)
        JE-->>User: 200 OK { bridgeText, concernBanner?, nextSessionLabel: "Opens tomorrow morning" }
      else Mid-Session Turn
        opt Next QID is Layer 3 Adaptive
          JE->>BS: createAdaptiveQuestion(journeyId, qid) + Leading-Guard validator
        end
        JE-->>User: 200 OK { nextQuestion, concernBanner? }
      end
    end
  end
```

### 3.3 Module responsibilities and TypeScript interface contracts

| # | Module (`src/modules/*`) | Core responsibilities | Exposed internal interface (key methods) | Owns tables |
|---|---|---|---|---|
| **1** | `identity-consent` | Anonymous session bootstrap, scanner-safe OTP/magic-link & WebAuthn Passkey upgrade, `18+` gate & minor purge, granular GDPR Art. 9 / DPDP / AI-sharing consent ledger, regional routing, crypto-shred orchestration | `verifyRequest(req): Promise<AuthPrincipal>`; `recordConsent(personId, scope, version)`; `unwrapPersonDek(personId): Promise<CryptoKey>`; `shredPerson(personId): Promise<ShredReceipt>` | `persons`, `consent_records`, `person_keys` *(isolated non-PITR store)*, `deleted_person_hmacs` |
| **2** | `journey-engine` | 5-day state machine, server-authoritative `>=10h` overnight rollover (`next_unlock_at`), Standard (max 1 concrete step on Green) vs Gentle IDK handling, session progression, `Idempotency-Key` guard | `startJourney(personId, entryPoint): Promise<JourneyState>`; `submitTurn(cmd): Promise<TurnOutcome>`; `getSessionState(journeyId, now): Promise<SessionView>` | `journeys`, `sessions`, `answers` |
| **3** | `question-bank` | Immutable human-authored L1/L2 questions, permanent QIDs (`1..N`), entry-point safety tiers (`green`\|`amber`\|`red`), concrete IDK redirects, multilingual localization | `getQuestion(qid, locale): QuestionSpec`; `getDayPlan(entryPoint, day): DayPlan` | Read-only repo config + `question_snapshots` |
| **4** | `safety` | Pre-AI screening (`none` \| `concern` \| `acute`), EN/HI/Hinglish/TA/Tanglish/NL/DE crisis & minor lexicon + fast/deep LLM ensemble, fail-closed timeout handler, verified regional helpline directory, `72h` acute cooling lock, paywall suppression | `screenText(input: SafetyInput): Promise<SafetyVerdict>`; `getHelplines(countryCode, locale): Helpline[]` | `safety_events` |
| **5** | `ai-orchestration` | Central LLM gateway, regional ZDR endpoint routing, DSQ `429`/`503` cross-provider failover, thinking-budget caps, Zod schema validation + `1x` repair retry, prompt cache keys, token ledger | `generateStructured<T>(spec: PromptSpec<T>, ctx): Promise<ValidatedOutput<T>>`; `streamSynthesis(spec, ctx): AsyncIterable<Chunk>` | `ai_call_telemetry` *(zero prompt/output text)* |
| **6** | `bridge-synthesis` | `<40-word` Bridge generation + post-20:00 containment framing + advice/length guard; L3 adaptive question + leading-guard; Day 5 dual-culture pattern map + `>=2` pre-Bridge multi-day quote verifier + 500–800w hedged synthesis + label stripper + `"In your words"` QID 29 rendering | `createBridge(journeyId, day)`; `createAdaptiveQuestion(journeyId, qid)`; `createDay5Synthesis(journeyId)`; `recordLandedFeedback(...)` | `bridges`, `pattern_flags`, `syntheses`, `insight_feedback` |
| **7** | `memory` | Opt-in cross-journey longitudinal retrieval (decrypting prior priorities/bridges *only* when `memory_opt_in = true`, `excluded_from_ai = false`, and journey not Red/acute-flagged), annual Anniversary eligibility | `getLongitudinalContext(personId, currentJourneyId)`; `findAnniversaryCandidates(date)` | `memory_links`, `anniversary_dispatches` |
| **8** | `payments-entitlements` | Razorpay (`IN`) & Paddle (`Global`) checkout creation, raw HMAC webhook verification, idempotent event deduplication, SKU entitlement state machine, 14-day 1-click refunds, distress-state paywall block | `createCheckout(personId, journeyId, market)`; `handleWebhook(provider, rawBody, headers)`; `hasEntitlement(personId, journeyId, sku)`; `refundOrder(orderId)` | `orders`, `webhook_events`, `entitlements` |
| **9** | `notifications` | Overnight unlock emails, scanner-safe OTP mail, Web Push VAPID dispatch, Silent Bookmark suppression, opt-in WhatsApp utility nudges, one-click unsubscribe, zero-tracking-pixel enforcement | `enqueueUnlockNotice(journeyId, unlockAt)`; `sendTransactional(msg: RedactedMailSpec)` | `notification_jobs`, `push_subscriptions` |
| **10** | `analytics` | Server-side privacy funnel telemetry (counts, durations, retention cohorts, `"Did this land?"` aggregate rates, CA `SB 243` anonymous crisis-referral counts) forwarded to PostHog Cloud EU | `trackEvent(anonCohortId, eventName, safeNumericProps)` | Stateless emitter *(compile-time allowlist)* |
| **11** | `admin-review` | Break-glass audit-logged review queue for **user-initiated** false-positive safety reports, synthetic red-team audits, model kill-switches, quarterly helpline verification | `listFlaggedEvents(filter)`; `resolveSafetyReview(eventId, reviewerId, resolution)` | `human_review_queue`, `admin_audit_log` |

---

## 4. Person-rooted data model sketch (entities, keys, encryption per field)

### 4.1 Entity-relationship diagram

```mermaid
erDiagram
  PERSONS ||--o{ CONSENT_RECORDS : "records statutory consent"
  PERSONS ||--|| PERSON_KEYS_NON_PITR : "wrapped DEK in isolated non-PITR DB"
  PERSONS ||--o{ JOURNEYS : "owns 1..N across years"
  PERSONS ||--o{ SAFETY_EVENTS : "logs zero-prose safety gates"
  PERSONS ||--o{ ORDERS : "initiates checkouts"
  PERSONS ||--o{ ENTITLEMENTS : "holds keepsake access"
  PERSONS ||--o{ PUSH_SUBSCRIPTIONS : "registers optional VAPID"
  PERSONS ||--o{ MEMORY_LINKS : "opts into longitudinal recall"
  PERSONS ||--o{ ANNIVERSARY_DISPATCHES : "receives 365d prompt"

  JOURNEYS ||--o{ SESSIONS : "contains days 1..5"
  SESSIONS ||--o{ ANSWERS : "stores encrypted turns"
  JOURNEYS ||--o{ BRIDGES : "1 overnight bridge per day"
  JOURNEYS ||--o{ PATTERN_FLAGS : "invisible dual-coded patterns"
  JOURNEYS ||--o| SYNTHESES : "Day 5 hedged synthesis"
  SYNTHESES ||--o{ INSIGHT_FEEDBACK : "Did this land / Edit / Remove"
  JOURNEYS ||--o{ NOTIFICATION_JOBS : "schedules 10h & 365d notices"
  ORDERS ||--o{ ENTITLEMENTS : "grants / revokes"
  SAFETY_EVENTS ||--o| HUMAN_REVIEW_QUEUE : "only on user opt-in appeal"

  PERSONS {
    uuid id PK "UUIDv7 person root"
    text home_region "in | eu"
    text country_code "ISO-3166-1 alpha-2"
    boolean age_attested_18 "mandatory >=18"
    boolean memory_opt_in "default false"
    boolean anniversary_opt_in "default false"
    text notification_pref "email | push | silent | whatsapp_optin"
    bytea email_ciphertext "AES-256-GCM w/ DEK"
    bytea email_hmac_idx "HMAC-SHA256(pepper, email)"
    timestamptz created_at
  }

  PERSON_KEYS_NON_PITR {
    uuid person_id PK "Logical FK; 0-day PITR DB"
    bytea wrapped_dek "KMS-wrapped 256-bit DEK"
    int key_epoch "Weekly KMS KEK version"
    timestamptz rotated_at
  }

  CONSENT_RECORDS {
    uuid id PK
    uuid person_id FK
    text consent_type "gdpr_art9 | dpdp_core | ai_processing | memory"
    text policy_sha256
    boolean granted
    timestamptz recorded_at
  }

  JOURNEYS {
    uuid id PK
    uuid person_id FK
    text entry_point "e.g. career_fog, breakup"
    text safety_tier "green | amber | red"
    text safety_state "none | concern | acute"
    boolean paywall_suppressed "true if concern/acute"
    int current_day "1..5"
    timestamptz next_unlock_at "server-authoritative >=10h"
    timestamptz cooling_until "72h if acute"
    bytea crisis_type_ciphertext "encrypted internal framing"
    timestamptz started_at
    timestamptz completed_at
  }

  SESSIONS {
    uuid id PK
    uuid journey_id FK
    int day "1..5 UNIQUE(journey_id, day)"
    bytea overnight_reflection_ciphertext "QID Opener"
    timestamptz opened_at
    timestamptz completed_at
  }

  ANSWERS {
    uuid id PK
    uuid session_id FK
    uuid person_id FK
    int qid "immutable Question Bank ID"
    text question_layer "L1_fixed | L2_entry | L3_adaptive"
    int idk_count
    text safety_level "none | concern | acute"
    boolean excluded_from_ai "true on acute"
    int char_bucket "rounded bucket (e.g. 0-100, 100-300)"
    bytea answer_ciphertext "AES-256-GCM + AAD"
    bytea adaptive_q_ciphertext "encrypted L3 prompt"
    timestamptz created_at
  }

  BRIDGES {
    uuid id PK
    uuid journey_id FK
    int day "1..5"
    int word_count "validated <40"
    text model_id
    text prompt_version
    bytea bridge_ciphertext "AES-256-GCM + AAD"
    timestamptz created_at
  }

  PATTERN_FLAGS {
    uuid id PK
    uuid journey_id FK
    text model_id
    text prompt_version
    bytea pattern_payload_ciphertext "dual-culture reading + >=2 quotes"
    timestamptz created_at
  }

  SYNTHESES {
    uuid id PK
    uuid journey_id FK
    boolean none_fit_me
    text model_id
    text prompt_version
    bytea synthesis_ciphertext "500-800w hedged prose"
    bytea insights_ciphertext "structured insight cards"
    bytea priorities_ciphertext "In your words (QID 29)"
    timestamptz created_at
  }

  INSIGHT_FEEDBACK {
    uuid id PK
    uuid synthesis_id FK
    int insight_index
    text verdict "fits | edited | removed | did_not_land"
    timestamptz created_at
  }

  SAFETY_EVENTS {
    uuid id PK
    uuid person_id FK
    text level "concern | acute | minor_blocked"
    text classifier_source "lexicon | fast_llm | deep_llm | timeout_fail_closed"
    boolean escalated
    int latency_ms
    timestamptz created_at
  }

  HUMAN_REVIEW_QUEUE {
    uuid id PK
    uuid safety_event_id FK
    bytea redacted_snippet_ciphertext "only on user opt-in appeal"
    timestamptz expires_at "strict 14-day auto-purge TTL"
  }

  ORDERS {
    uuid id PK
    uuid person_id FK
    uuid journey_id FK
    text provider "razorpay | paddle"
    text provider_order_id
    text currency "INR | USD | EUR | GBP"
    int amount_minor
    text status "created | paid | refunded | disputed"
    timestamptz created_at
  }

  WEBHOOK_EVENTS {
    text provider PK
    text provider_event_id PK
    timestamptz processed_at
  }

  ENTITLEMENTS {
    uuid id PK
    uuid person_id FK
    uuid journey_id FK
    text sku "journey_keepsake_pack"
    text status "active | refunded | revoked"
    timestamptz granted_at
    timestamptz revoked_at
  }

  NOTIFICATION_JOBS {
    uuid id PK
    uuid person_id FK
    uuid journey_id FK
    text channel "email | web_push | whatsapp_optin"
    text template_key "unlock_ready | anniversary"
    timestamptz scheduled_for
    text status "queued | dispatched | suppressed_silent | failed"
  }

  PUSH_SUBSCRIPTIONS {
    uuid id PK
    uuid person_id FK
    bytea endpoint_ciphertext "VAPID endpoint + p256dh/auth keys"
    timestamptz created_at
  }

  MEMORY_LINKS {
    uuid id PK
    uuid person_id FK
    uuid source_journey_id FK
    uuid target_journey_id FK
    timestamptz linked_at
  }

  ANNIVERSARY_DISPATCHES {
    uuid id PK
    uuid person_id FK
    uuid journey_id FK
    date scheduled_date
    timestamptz sent_at
  }
```

### 4.2 Field-by-field encryption and indexing specification

Every `*_ciphertext` `BYTEA` column stores a self-describing binary envelope:
`version (1B = 0x01) || key_epoch (4B uint32) || iv_96bit (12B random) || aes256_gcm_tag (16B) || ciphertext (NB)`
bound via AEAD Additional Authenticated Data (`AAD = person_id || ":" || table_name || ":" || column_name || ":" || row_id`) so an attacker with raw SQL write access cannot transplant or replay ciphertexts across users, tables, or rows [76].

| Entity | Primary / Foreign Keys | Plaintext metadata (SQL-queryable) | Envelope-encrypted (`AES-256-GCM` per-person DEK) | Pseudonymised / Hashed |
|---|---|---|---|---|
| `persons` | `id` UUIDv7 PK | `home_region`, `country_code`, `age_attested_18`, `memory_opt_in`, `anniversary_opt_in`, `notification_pref`, `created_at` | `email_ciphertext` *(decrypted only inside mailer)* | `email_hmac_idx` (`HMAC-SHA256(pepper, lower(email))` for unique lookup) |
| `consent_records` | `id` UUIDv7 PK, `person_id` FK `CASCADE` | `consent_type` (`gdpr_art9`, `dpdp_core`, `ai_processing`, `memory`, `anniversary`), `policy_sha256`, `granted`, `recorded_at` | None *(immutable statutory audit proof; tombstoned/deleted per law)* | `ip_country_only` *(raw IP never persisted in Postgres)* |
| `journeys` | `id` UUIDv7 PK, `person_id` FK `CASCADE` | `entry_point`, `safety_tier` (`green`\|`amber`\|`red`), `safety_state`, `paywall_suppressed`, `current_day` (`1..5`), `next_unlock_at`, `cooling_until`, `started_at`, `completed_at` | `crisis_type_ciphertext` *(burnout\|identity\|existential\|transition — encrypted so a DB dump never labels a user's crisis)* | — |
| `sessions` | `id` UUIDv7 PK, `journey_id` FK, `(journey_id, day)` UNIQUE | `day` (`1..5`), `opened_at`, `completed_at` | `overnight_reflection_ciphertext` *(Day 2–5 Opener)* | — |
| `answers` | `id` UUIDv7 PK, `session_id` FK, `person_id` FK | `qid` *(permanent int)*, `question_layer`, `idk_count`, `safety_level`, `excluded_from_ai`, `char_bucket` *(coarse 100-char bin, avoiding exact byte-length side channels)*, `created_at` | `answer_ciphertext`, `adaptive_q_ciphertext` *(encrypted because L3 questions reference earlier answers!)* | — |
| `bridges` | `id` UUIDv7 PK, `(journey_id, day)` UNIQUE | `day`, `word_count`, `model_id`, `prompt_version`, `created_at` | `bridge_ciphertext` | — |
| `pattern_flags` | `id` UUIDv7 PK, `journey_id` FK | `model_id`, `prompt_version`, `created_at` | `pattern_payload_ciphertext` *(JSON: dual-culture framing, confidence, verbatim pre-Bridge quotes)* | — |
| `syntheses` & `insight_feedback` | `id` UUIDv7 PK, `journey_id` FK | `insight_index`, `verdict` (`fits`\|`edited`\|`removed`\|`did_not_land`), `none_fit_me`, `model_id`, `prompt_version` | `synthesis_ciphertext`, `priorities_ciphertext` *(QID 29 verbatim `"In your words"`)*, `insights_ciphertext` | — |
| `safety_events` & `human_review_queue` | `id` UUIDv7 PK, `person_id` FK | `level`, `classifier_source`, `escalated`, `latency_ms`, `created_at`, `expires_at` | `redacted_snippet_ciphertext` *(populated ONLY on explicit user opt-in appeal; 14-day auto-purge TTL)* | — |
| `orders`, `webhook_events`, `entitlements` | `id` UUIDv7 PK, `person_id` FK, `journey_id` FK | `sku`, `currency`, `amount_minor`, `status`, `granted_at`, `revoked_at` | Billing PII stays at Razorpay / Paddle MoR | `provider_order_id`, `provider_event_id` |

---

## 5. Encryption and key-management design, including crypto-shredding

### 5.1 Transport, disk, and the `pgsodium` / Supabase Vault verification (Question 6)

- **EVIDENCE (TLS 1.3 & Disk Encryption):** Enforce **TLS 1.3 (RFC 8446)** [73] (`TLS_AES_256_GCM_SHA384` / `TLS_CHACHA20_POLY1305_SHA256`) at Cloudflare and Cloud Run ingress with `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`, plus verified TLS (`sslmode=verify-full`) between Cloud Run, Supavisor/Postgres, and Non-PITR Key Registry. Cloud volume encryption at rest (`AES-256` on AWS EBS / GCP Persistent Disk) protects *only* against physical disk disposal—any leaked `service_role` credential, SQL injection, misconfigured RLS policy, or stolen logical `pg_dump` returns full plaintext unless application-layer encryption is used.
- **EVIDENCE (Verified status of Supabase `pgsodium` and Supabase Vault):** Direct inspection of Supabase's official documentation confirms **`pgsodium`** (specifically Server Key Management and Transparent Column Encryption) is marked **pending deprecation** and explicitly discouraged for new projects due to high operational complexity, key-leakage surface in SQL views/functions, and misconfiguration risk [39]. Conversely, **Supabase Vault** (`vault.secrets`) remains supported and independent of `pgsodium`, but is architected for storing small sets of application secrets (API tokens, webhook keys)—not per-user, high-concurrency row encryption [39, 40].
- **EVIDENCE & INFERENCE (KMS Envelope Encryption cost maths under NIST SP 800-57 Rev. 5 [37, 38, 76]):** AWS KMS charges `$1.00/month` per customer-managed key plus `$0.03` per `10,000` requests [37]; GCP Cloud KMS charges `$0.06/month` per active software key version (`$1.00–$2.50` HSM) plus `$0.03` per `10,000` operations [38]. Provisioning 1 KMS key per user would cost `$60,000/month` (GCP) to `$1,000,000/month` (AWS) at `1M` users! Under **NIST SP 800-57 Part 1 Rev. 5** envelope hierarchy [76], generating a unique 256-bit Data Encryption Key (`DEK`) per `person_id` via CSPRNG (`crypto.randomBytes(32)`) and wrapping that `DEK` with **one regional GCP Cloud KMS Key Encryption Key (`KEK`)** (`projects/spiral-in/locations/asia-south1/...` and `europe-west3`, binding KMS `additionalAuthenticatedData = person_id`) costs `<$1/month` in key storage. Caching unwrapped `CryptoKey` objects in Cloud Run isolate memory (`max 5,000` entries, `TTL = 300s`, non-extractable WebCrypto key handle, evicted immediately on delete/error) limits KMS RPCs to `~12` per MAU/month (`$3.60/month` per `100k` MAU [38]).

### 5.2 Backup-proof crypto-shredding and key rotation

- **INFERENCE (The PITR backup trap):** If `wrapped_dek` sits inside the same PostgreSQL instance as `answer_ciphertext` under a static `KEK`, executing `DELETE FROM persons WHERE id = $1` removes live tuples while leaving both `wrapped_dek` and `answer_ciphertext` intact inside 7-day Point-in-Time Recovery (PITR) WAL archives. Anyone compromising a 5-day-old backup alongside live KMS `Decrypt` permissions could still unwrap a deleted user's reflections.
- **RECOMMENDATION (Three-layer cryptographic erasure aligned with NIST SP 800-88 Rev. 2 & UK ICO [35, 36]):**
  1. **Isolated Non-PITR Key Registry:** Store `person_keys (person_id, wrapped_dek, key_epoch)` in a dedicated tiny regional database (e.g., a Multi-AZ Cloud SQL / RDS PostgreSQL micro-instance configured with synchronous standby HA failover for hardware resilience, **0-day automated backup retention, and PITR disabled**). When a user invokes GDPR Art. 17 / DPDP Sec. 12 erasure, `DELETE FROM person_keys WHERE person_id = $1` + targeted `VACUUM` + NIST SP 800-88 Rev. 2 key zeroization [36] destroys the sole copy of `wrapped_dek` in milliseconds, immediately rendering every historical PITR snapshot of the main database computationally unrecoverable [35, 36].
  2. **Weekly Epoch KEK Rotation & Destruction:** Rotate a new GCP Cloud KMS `KEK` version every 7 days (`4` active versions × `$0.06 = $0.24/month` [38]). A weekly background job re-wraps active (non-deleted) `person_keys` rows from `KEK_{W-1}` to `KEK_{W}` (batches of `1,000` rows), then schedules permanent KMS key-version destruction (`DestroyCryptoKeyVersion`) of `KEK_{W-2}` once the 7-day PITR window expires. Within `<=14` days, even an illicitly exfiltrated `wrapped_dek` can never be unwrapped because its root KMS key material no longer exists anywhere on Earth.
  3. **Post-Restore Tombstone Scrub:** Keep an append-only `deleted_person_hmacs (person_id_hmac, deleted_at)` ledger in the Key Registry; if disaster recovery ever restores the main Postgres DB from PITR, a mandatory startup gate purges any resurrected ciphertext rows matching tombstoned IDs before Cloud Run accepts user traffic.

### 5.3 Field-level encryption trade-offs, why E2EE breaks server AI, Confidential Computing, and zero-content logging

- **Field-level encryption trade-offs:** Encrypted columns preclude SQL `ILIKE`, full-text `tsvector` search, or `GROUP BY` on encrypted payloads, and prevent human support engineers from viewing a user's synthesis unless the user explicitly shares a screenshot. For Spiral, this is an architectural strength: product analytics require only plaintext counters (`current_day`, `verdict`, `idk_count`), never user prose.
- **Why client-side End-to-End Encryption (E2EE) conflicts with server-side AI—and 2025–2026 Confidential Computing options:** True client E2EE keeps raw decryption keys exclusively on the user's device, whereas Spiral's server must inspect plaintext turns to run fail-closed safety triage, detect 5-day cross-session patterns, and draft syntheses. **EVIDENCE:** Hardware-attested GPU Trusted Execution Environments—specifically **NVIDIA H100/H200 Confidential Computing** (AES-256-GCM encrypted HBM + encrypted PCIe bounce buffers paired with AMD SEV-SNP / Intel TDX CPU enclaves, `~4%–15%` throughput overhead), GCP Confidential VMs with A3/H100 GPUs, and attested enclave providers (e.g., Tinfoil)—allow open-weight models (`Gemma 3 27B`, `Llama 4`, `Qwen 3`) to decrypt user prompts exclusively inside hardware-attested enclave RAM invisible to the host OS and cloud provider [90]. **RECOMMENDATION:** At `1k–50k` MAU, dedicated Confidential H100 GPUs (`~$2,500–$4,000/month` floor, with sparse serverless availability in `asia-south1` Mumbai) are uneconomical for a bootstrapped founder, and open-weight models trail frontier Pro/Sonnet models on subtle anti-leading South Asian collectivist nuance. State plainly in Spiral's privacy notice: *"Your reflections are encrypted with your personal key whenever stored, decrypted briefly in regional server memory solely to generate your reflections under zero-training contracts, never read by humans, and permanently crypto-shredded in one tap."* Revisit Confidential GPU TEEs at Phase 3 (`>100k` MAU or B2B Wellbeing).
- **Pseudonymisation & compile-time zero-content logging:** Hash lookup keys (`email`) with a KMS-wrapped secret pepper (`HMAC-SHA256`). Enforce a custom `safeLogger` (`src/lib/log.ts`) whose TypeScript signature accepts only scalar/enum allowlists (`personRef: BrandedShaPrefix8`, `journeyId`, `qid`, `charBucket`, `latencyMs`, `safetyLevel`, `modelId`, `promptVersion`). Passing `Request`, `Error.cause` SQL bind parameters, or unredacted `string` fields fails `tsc --noEmit` via TypeScript Branded Types (`Redacted<T>`).

---

## 6. STRIDE threat model, with controls mapped to OWASP ASVS and the OWASP LLM Top 10

**Foundational security axiom:** *No internet-connected system is unhackable.* Spiral assumes every perimeter will eventually fail—a zero-day framework bypass, a compromised npm dependency, or an exposed database backup—and engineers strict compartmentalisation so a breach of any single layer exposes near-zero human reflections.

### 6.1 Standards baseline: OWASP ASVS 5.0, OWASP Top 10:2025, and OWASP LLM Top 10 (2025)

- **OWASP ASVS 5.0 (May 2025, 17 chapters, ~350 requirements) [41]:** **RECOMMENDATION:** Adopt **Level 2 (Standard)** across all 17 chapters—built for applications processing sensitive personal data—augmented with targeted **Level 3** controls in **V6 (Authentication)**, **V11 (Cryptography: authenticated per-person envelope encryption & epoch key destruction)**, **V14 (Data Protection: zero sensitive content in logs, URLs, caches, or client storage)**, and **V16 (Security Logging & Auditability)**. Full L3 across all 350 items mandates multi-person separation-of-duties governance infeasible for a solo founder.

### 6.2 Full STRIDE threat model mapped to OWASP ASVS 5.0, OWASP Top 10:2025, and OWASP LLM Top 10 (2025)

| STRIDE Category | Concrete Spiral Threat Scenario | OWASP Top 10:2025 & ASVS 5.0 Mapping [41, 42] | OWASP LLM Top 10 (2025) Mapping [43] | Preventive & Blast-Radius Containment Controls |
|---|---|---|---|---|
| **S — Spoofing** | Attacker hijacks anonymous session, consumes pre-fetched magic link, or spoofs Razorpay/Paddle webhooks to mint paid keepsakes | `A07:2025` Authentication Failures; `ASVS V6, V7, V10` | — | `__Host-` `HttpOnly; Secure; SameSite=Lax` cookies; POST-confirmed magic links + 6-digit OTP; WebAuthn Passkeys [75, 77]; raw-body HMAC-SHA256 webhook verification + `<=300s` replay window |
| **T — Tampering** | Client clock spoofed to skip 10h gap; SQL attacker swaps `answer_ciphertext` between users; indirect/direct prompt injection in Day 1 answer tries to force Day 5 synthesis into self-harm encouragement, clinical diagnosis, or XSS | `A01:2025` Broken Access Control, `A04:2025` Cryptographic Failures, `A05:2025` Injection; `ASVS V2, V3, V11` | **`LLM01:2025` Prompt Injection**, **`LLM04:2025` Data & Model Poisoning**, **`LLM05:2025` Improper Output Handling** | Server-only `NOW() >= next_unlock_at`; AEAD `AAD = person_id:table:col:id` blocks ciphertext transplant; XML-fenced `<untrusted_user_reflection>` blocks + instruction hierarchy (or GCP Model Armor [90]); zero fine-tuning on unverified user text (`LLM04`); deterministic post-validators + React text escaping (never `dangerouslySetInnerHTML`, `LLM05`) |
| **R — Repudiation** | Disputed GDPR Art. 9 / DPDP consent, disputed erasure execution, or silent break-glass admin viewing of an appealed safety snippet | `A09:2025` Security Logging & Alerting Failures; `ASVS V16` | — | Immutable `consent_records` with `policy_sha256`; signed cryptographic `ShredReceipt`; append-only `admin_audit_log` exported to Object-Lock write-once bucket (180d India CERT-In compliance [32]) |
| **I — Information Disclosure** | Stolen Postgres PITR backup; middleware auth bypass (`CVE-2025-29927` [19]); cross-user prompt-cache bleed or LLM leaking internal pattern keys (`people_pleasing`); shared-phone lock-screen/browser history outing a queer, abused, or faith-questioning user | `A01:2025`, `A02:2025` Security Misconfiguration, `A04:2025`; `ASVS V8, V11, V12, V14` | **`LLM02:2025` Sensitive Information Disclosure**, **`LLM07:2025` System Prompt Leakage**, **`LLM08:2025` Vector & Embedding Weaknesses** | Per-person AES-256-GCM envelope encryption + isolated non-PITR `person_keys` + weekly KEK destruction; handler-level auth + Postgres `FORCE RLS`; prompt caches strictly restricted to static system rubrics (never cross-user text); zero multi-tenant vector RAG (`LLM08` eliminated); label-stripper regex (`LLM07`); Quick-Exit + App-PIN + neutral notifications + `Cache-Control: no-store` |
| **D — Denial of Service & Wallet Exhaustion** | Botnet floods `/api/v1/journeys/:id/turns` to burn `$10,000` in Vertex Pro tokens; Vertex DSQ `429`/`503` storm stalls Day 5 synthesis; safety classifier timeout fails open (`none`) during acute crisis | `A06:2025` Insecure Design, `A10:2025` Mishandling of Exceptional Conditions; `ASVS V4, V15` | **`LLM10:2025` Unbounded Consumption** | Multi-tier Upstash Redis sliding-window rate limits (`15` turns/hr/person, `2` syntheses/day, `5` new journeys/hr/IP); hard `<=4,000` char input cap + bounded `thinkingBudget`/`maxOutputTokens`; GCP billing pub/sub circuit breaker; **fail-closed** safety timeout -> `concern` (`A10`) |
| **E — Elevation of Privilege & Excessive Agency** | Compromised npm package exfiltrates cloud credentials (`slopsquatting`); LLM granted tool-calling mutates DB or grants entitlements; AI coding agent weakens RLS or commits `.env`; LLM fabricates directive medical/legal claims | `A03:2025` Software Supply Chain Failures, `A08:2025` Software/Data Integrity Failures; `ASVS V13, V15` | **`LLM03:2025` Supply Chain**, **`LLM06:2025` Excessive Agency**, **`LLM09:2025` Misinformation** | **Zero LLM tool-calling / zero DB write agency** (`LLM06`—models return pure JSON validated by Zod); Cloud Run Workload Identity Federation (zero static JSON service keys); 7-day npm release cooldown + lockfile provenance (`A03`/`LLM03`); `>=2` verbatim pre-Bridge quotes across `>=2` days + mandatory `"Or it may simply be that..."` counter-readings (`LLM09`) |

### 6.3 Perimeter controls, DevSecOps pipeline, market-split pentesting, Incident Response, and certifications

- **Rate limiting, Cloudflare Turnstile, and non-negotiable safety/accessibility exemptions:**
  - Enforce layered rate limits via Cloudflare WAF + Upstash Redis (`POST /api/v1/journeys`: `5/hr/IP`; `POST /api/v1/journeys/:id/turns`: `15/hr/person_id`; `POST /api/v1/auth/otp/request`: `4/hr/email+IP`).
  - Deploy **Cloudflare Turnstile** in non-interactive mode (free up to `1M` `siteverify` calls/month [44]) *only* on anonymous journey bootstrap and OTP request routes. **Ethical & accessibility invariant:** **Never** place Turnstile, rate limits, or auth walls in front of `/paused` or `/api/v1/helplines`, and provide an accessible fallback for blind screen-reader, neurodivergent, or Tor/VPN privacy users whose browsers fail silent attestation [44, 83].
- **Security headers:** Nonce-based `Content-Security-Policy` (`default-src 'self'; script-src 'self' 'nonce-{random}' 'strict-dynamic'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'`), **`Referrer-Policy: no-referrer`** (preventing external helpline sites from seeing `https://spiral.../paused` in `Referer`!), `X-Content-Type-Options: nosniff`, `Cross-Origin-Opener-Policy: same-origin`, and `Permissions-Policy: camera=(), microphone=(), geolocation=(), interest-cohort=()`.
- **Secrets, SAST, SCA, and DAST:** Mount runtime secrets from **GCP Secret Manager** via Workload Identity (and GitHub Actions OIDC—zero long-lived cloud keys). Run **Dependabot + Google OSV-Scanner** (SCA), **GitHub CodeQL + Semgrep** with custom rules banning raw SQL outside repositories or `@google/genai` imports outside `ai-orchestration` (SAST), and nightly **OWASP ZAP** baseline scans against staging (DAST).
- **Affordable penetration testing by market (`ESTIMATED` 2026 startup grey-box web/API + LLM prompt-injection scope):**
  - **India:** CERT-In empanelled security auditors or startup-focused specialists (e.g., Astra Security, Appsecco) cost **`₹1.0L–₹2.2L` (`~$1,200–$2,600/year`)**—ideal before opening Amber/Red tiers in India.
  - **Europe / UK:** Boutique **CREST**-accredited testers or European PTaaS platforms (e.g., Pentest-Tools, Strike, Cure53 micro-scopes) run **`€3,000–€6,500` (`~$3,250–$7,000`)**.
  - **United States:** Startup PTaaS engagements (e.g., Cobalt, Vanta-partner boutiques) run **`$4,000–$9,500`**. Commission India CERT-In/ASVS L2 testing pre-Amber launch (`~10k` MAU) and CREST/US testing when B2B or Red-tier scale warrants.
- **Multi-clock Incident Response Plan (`docs/runbooks/irp-templates.md`):**
  1. **`T + 0 to 1 hour` (Contain & Triage):** Flip feature kill-switch (halt AI mutations or rotate secret/epoch `KEK`), snapshot Cloud Run logs, and inspect `person_keys` + Cloud KMS Audit Logs (`Decrypt` calls) to establish cryptographically whether `DEK`s were unwrapped (distinguishing uncompromised ciphertext exposure from a plaintext breach).
  2. **`T + <6 hours` — India CERT-In clock [32]:** Report covered cyber incidents (unauthorized access, data leak, targeted DoS) to `incident@cert-in.org.in` within **6 hours of noticing**, backed by 180-day Indian ICT audit logs [32].
  3. **`T + "Without delay" & <=72 hours` — India DPBI + EU/UK GDPR parallel clocks [31, 33, 78]:** Under **GDPR Art. 33/34** (and UK GDPR), notify the competent Lead/local DPA (e.g., Dutch *Autoriteit Persoonsgegevens*, German *BfDI*/Landesbeauftragte, UK *ICO*) within **72 hours** if risk is likely; if leaked data was AES-256-GCM encrypted with uncompromised `DEK`/`KEK`s, Art. 34(3)(a) exempts individual distress-inducing user notices [33]. **Crucial statutory contrast:** Under **India's DPDP Act Section 8(6) & DPDP Rules 2025** [31, 78], *every* personal data breach carries **no materiality or encryption safe-harbour exemption**—intimate initial notice to both the Data Protection Board of India (DPBI) and affected Data Principals without delay, followed by detailed filing within **72 hours**.
  4. **`T + <=30 to 60 days` — United States FTC HBNR & State AG clocks [80]:** Under the **FTC Health Breach Notification Rule (`16 CFR Part 318`)**, notify affected US individuals and the FTC without unreasonable delay and within **60 calendar days** (within **10 business days** to the FTC if `>=500` people are affected) [80], alongside stricter US state statutes (`30 days` in states like Washington/Florida/Colorado).
- **When SOC 2 Type II or ISO/IEC 27001:2022 becomes worth it:** Defer during B2C (`$5,000–$15,000` in India via Sprinto/Scrut + CERT-In auditor; `$12,000–$30,000` in US/EU via Vanta/Drata + CPA/Accredited Body, plus `80–120` founder hours). Trigger **ISO/IEC 27001:2022** first (recognised across EU, UK, and Indian enterprise buyers) or **SOC 2 Type II** (for US HR buyers) only when B2B Wellbeing LOIs exceed **`$30k–$50k` ARR**.

---

## 7. AI provider comparison and routing design

### 7.1 Evidence: Provider pricing, rate limits, retention/training rules, regionality, and LLM behaviour research

**Verified API pricing, rate-limit, and governance matrix (`REPORTED`, November 28, 2026 official documentation) [50–53, 90, 91]:**

| Provider & Model Tier | Input / `1M` tokens | Output / `1M` tokens (incl. thinking) | Cached input / `1M` | Rate limits (`RPM` / `TPM`) [90, 91] | Zero Data Retention (`ZDR`) & Training Terms | Regional inference (`IN` Mumbai & `EU` Frankfurt/NL) | Reflective quality & multilingual notes (`HI`, `TA`, Hinglish, Tanglish, `NL`, `DE`) |
|---|---|---|---|---|---|---|---|
| **Google Gemini Flash-Lite (`2.5` / `3.x` via Vertex AI)** [50] | `$0.25–$0.30` | `$1.50–$2.50` | `$0.025–$0.03` | Vertex DSQ (`~1,000+` RPM / `4M+` TPM baseline + burst pool) [90] | **AI Studio Free:** trains on data & barred in EEA/UK/CH & `<18` [51]. **Vertex AI:** zero training; ZDR abuse-log opt-out | **Yes:** Vertex AI `asia-south1` (Mumbai) & `europe-west3`/`west4` | Ultra-low latency (`~180–320 ms` p95); strong Devanagari, Tamil, Romanized Hinglish/Tanglish, Dutch & German tokenisation |
| **Google Gemini Flash (`3.8 Flash` via Vertex AI)** [50] | `$0.75` *(`$1.50` Jan 1, 2027)* | `$3.75` *(`$7.50` Jan 1, 2027)* | `$0.075` *(`$0.15` Jan 2027)* | Vertex DSQ (`~1,000` RPM / `4M` TPM baseline + burst) [90] | Same Vertex AI CDPA / ZDR governance [50, 51] | **Yes:** Mumbai & Europe Vertex endpoints | Strong hot fallback for Bridges if Pro hits DSQ `429`/`503` |
| **Google Gemini Pro (`2.5` / `3.1 Pro` <=200k ctx; `4 Argon` reasoning)** [50] | `$2.00` *(>200k / Dec 1 Argon step-up: `$4.00–$7.20`)* | `$12.00` *(>200k / Dec 1 Argon: `$18.00–$36.00`)* | `$0.20` *(+`$0.50–$1/M/hr` storage)* | Vertex DSQ (`~360` RPM / `2M` TPM baseline; Provisioned Throughput optional) [90] | Same Vertex AI CDPA / ZDR governance [50, 51] | **Yes:** Mumbai & Europe Vertex endpoints | Deep 5-day synthesis & strong Hindi/Tamil/Hinglish/Dutch/German nuance; requires strict `thinkingBudget` cap |
| **Anthropic Claude Haiku `5.5` / `4.5`** [53] | `$0.10` (`5.5` <=100k) / `$1.00` (`4.5`) | `$0.50` (`5.5` <=100k) / `$5.00` (`4.5`) | `$0.01` / `$0.10` *(write `1.25×`)* | Tiers (`Start` -> `Scale`): `1,000–10,000` RPM; `2M–10M` ITPM; `400k–2M` OTPM [91] | Zero training on commercial API/Vertex/Bedrock; ZDR via enterprise/hyperscaler | **EU:** Vertex AI `eu` (`~10%` regional uplift). **IN:** staggered Bedrock `ap-south-1` | Fast, low-sycophancy structured JSON classification |
| **Anthropic Claude Sonnet `5.5` / `4.6`** [53] | `$2.00` (`5.5`) / `$3.00` (`4.6`) | `$10.00` (`5.5`) / `$15.00` (`4.6`) | `$0.20` / `$0.30` | Tiers (`Start` -> `Scale`): `1,000–10,000` RPM; `2M–10M` ITPM; `400k–2M` OTPM [91] | Zero training; Vertex AI / Bedrock regional terms | **EU:** Vertex AI `eu` multi-region | Benchmark for warm, restrained, non-advising prose in EN/NL/DE; `~1.3×–1.6×` higher token fertility on Tamil/Devanagari |
| **OpenAI `gpt-4.1-mini` / `gpt-5-mini` + `gpt-4.1` / `gpt-6-sol`** [52] | `$0.25–$0.50` (mini) / `$2.00` (deep) | `$1.00–$2.00` (mini) / `$8.00–$10.00` (deep) | `$0.05–$0.75` | Consolidated `Build` / `Launch` (`$100`) / `Grow` (`$500`): `5k–15k` RPM; `1M–40M` TPM [91] | Zero training by default; 30-day abuse log unless ZDR (`store=false`) approved | **EU:** full `eu.api.openai.com` inference. **IN:** `in.api.openai.com` storage residency | Reliable strict JSON schemas + **free `omni-moderation-latest`**; defaults to brisk/advising lists unless heavily constrained |
| **Open-weight (`Gemma 3 27B`, `Llama 4 MoE`, `Qwen 3`) on Vertex / Together / Fireworks** [90] | `$0.10–$0.90` | `$0.20–$0.90` | Provider-dependent | Serverless tier RPM (`600–6,000` RPM) or dedicated GPU throughput | Zero-retention endpoints on Fireworks/Together/self-hosted Cloud Run GPU | Self-hosted Cloud Run GPU / Vertex only for Mumbai residency | `~4×–6×` cheaper, **but** Romanized Tanglish/transliterated Tamil and subtle anti-leading restraint lag Gemini Pro & Sonnet |

**Behavioural, cultural, and intersectional AI-bias evidence from peer-reviewed literature (Part C Rules 4 & 13):**
- **RLHF Sycophancy & Clinical Stigma:** Sharma et al. (2024, *ICLR*; `5` frontier RLHF assistants evaluated across `4` free-form task suites; replicated across 2025–2026 audits) proved human preference training systematically rewards models for validating a user's stated or implied beliefs over neutrality [62]. Moore et al. (2025, *ACM FAccT*) demonstrated general-purpose LLMs express differential clinical stigma across diagnostic conditions and validate maladaptive cognitions—confirming LLMs must never improvise open-ended therapy chat [63].
- **WEIRD vs Indian Collectivist Bias:** Atari et al. (2023, *PsyArXiv*) and Tao, Viberg, Baker, & Kizilcec (2024, *PNAS Nexus*, benchmarking frontier LLMs against World Values Survey data across `107` countries/territories) established that English-prompted LLMs cluster tightly around WEIRD (Protestant Europe / English-speaking individualist self-expression) norms, exhibiting wide cultural distance from South Asian collectivist populations—though explicit cultural framing significantly narrows misalignment [64, 65]. Without dual-coded prompts, uncalibrated LLMs misread Indian filial responsibility or joint-family negotiation as pathological *"people-pleasing"*.
- **Indian Caste, Religion, LGBTQ+, and Dialect Prejudice (*IndiBias*, *Indian-BhED*, *WinoQueer*, *Nature* 2024):**
  - Sahoo et al. (*IndiBias*, 2024, NAACL/arXiv; Hindi & English paired bias dataset across caste, religion, gender, age, disability, and gender-caste intersections) and Khandelwal et al. (*Indian-BhED*, 2024, ACM GoodIT / Oxford Internet Institute) demonstrated that frontier generative and encoder models exhibit pronounced stereotypical associations along **Indian caste (Dalit/Adivasi/OBC vs dominant-caste)** and **religious (Muslim/minority)** axes—frequently stronger than Western race/gender baselines [84, 85].
  - Felkner et al. (*WinoQueer*, ACL 2023; `45,540` community-sourced counterfactual pairs) documented persistent anti-LGBTQ+ stereotyping across LLMs [86], while Hofmann et al. (2024, *Nature*, `633`, 147–154) proved RLHF masks overt slurs while preserving **covert dialect prejudice** (penalising non-standard dialects in high-stakes decisions) [87]—directly relevant to Indian English, Hinglish, Tanglish, and migrant second-language writers in NL/DE/UK.
- **Multilingual & transliterated input (`Hinglish`, `Tanglish`, transliterated `HI`/`TA`, `NL`, `DE`):** Romanized Hindi-English (*Hinglish*), Dutch (`NL`), and German (`DE`) achieve near-English comprehension on Gemini Pro, Claude Sonnet 5.5, and GPT-5/6, whereas **agglutinative Dravidian scripts (Tamil and Romanized *Tanglish*)** incur `1.4×–2.1×` higher token fertility (more tokens per word -> higher latency and cost) and sharper accuracy drops on `<30B` open-weight models [69, 72].
- **EU AI Act voice/audio hard boundary [81]:** Under EU AI Act Art. 3(39) and Recital 18, inferring emotion from *vocal prosody/pitch* triggers biometric emotion-recognition rules, whereas text-only semantic inquiry does not [81]. If voice dictation is added later, transcribe via stateless speech-to-text and **discard raw audio buffers immediately in memory** without acoustic sentiment scoring.

### 7.2 Tiered routing, DSQ resilience, structured JSON repair, prompt versioning, and evals

- **Recommended routing architecture:**
  - **Primary in India (`asia-south1` Mumbai) & Europe (`europe-west3`/`west4`):** Google Cloud Vertex AI using **Gemini Flash-Lite** (Safety Tier 1, IDK classification, lightweight redirects; `thinkingBudget: low`) + **Gemini Pro** (`2.5` / `3.1 Pro` pinned snapshot—avoiding unbudgeted auto-upgrades into `$20–$36/1M` `4 Argon` tiers!—for L3 adaptive questions, Bridges, Day 5 Pattern Map, and Day 5 Synthesis).
  - **Handling Vertex AI Dynamic Shared Quota (`DSQ`) "Ghost `429`s" [90]:** Because Vertex PayGo uses shared regional burst pools that can contract suddenly during regional enterprise spikes [90], configure `ai-orchestration` with `1` fast jittered retry (`250 ms`) on `429`/`503`, followed by immediate automatic circuit-breaker failover to **Gemini 3.8 Flash** (same Mumbai/Frankfurt region) or **Claude Sonnet 5.5** (`Vertex AI EU` for European journeys; ZDR-approved fallback for IN if regional Flash also fails).
- **Hard engineering lessons carried forward from Spiral's prototype:**
  1. **Never set tiny `maxOutputTokens` (e.g., `64`) when thinking is active:** Reasoning tokens count toward `maxOutputTokens` [50] and silently truncate `output_text` to empty string. Allocate `1,024` output tokens for Bridges and `6,144` for Day 5 Synthesis, enforcing `<40 words` and `500–800 words` in deterministic TypeScript post-validators.
  2. **Structured JSON validation & `1x` self-healing repair:** Pass Zod-derived JSON Schemas into `responseSchema`, then run `schema.safeParse()` plus deterministic business guards (zero `"you should"` / `"you need to"`, `<40` words, leading-question guard blocking `"don't you think"` / `"isn't it time"`, clinical-label stripper, and `>=2` verbatim pre-Bridge quotes across `>=2` distinct days). On failure, perform **one** repair call appending the exact validator violation; if attempt 2 fails, serve a human-authored neutral fallback question (for L3) or switch to the fallback model.
  3. **Strict latency budgets & timeouts:** Fast safety/IDK tier `2,500 ms` hard timeout (`1` retry at `300 ms` -> fail-closed `concern`); L3 Adaptive / Bridge `12,000 ms`; Day 5 Synthesis `35,000 ms` via SSE stream + DB status polling.
  4. **Prompt versioning & Eval gates:** Persist `prompt_version` (`semver` + `sha256` prefix) on every `bridges`, `pattern_flags`, and `syntheses` row. Run **Promptfoo** [47] in CI on every prompt/model PR (testing zero-advice, individualist/collectivist parity [64], *IndiBias* caste/religion neutrality [84], *WinoQueer* LGBTQ+ parity [86], Hinglish/Tanglish/NL/DE inputs) and **UK AISI Inspect** [48] quarterly for multi-turn sycophancy and jailbreak stress-testing. Use provider **Batch APIs (`-50%` token discount [50, 52, 53])** for all offline synthetic evaluations!

### 7.3 Turn-by-turn token maths and challenge to Part A's India unit economics (`₹499` vs `₹299`)

**Token ledger for 1 completed 5-day Spiral journey (`ESTIMATED` from 29 QIDs + 4 Day 2–5 Openers + 15% IDK redirect turns = `37` user turns, `8%` deep safety escalation, `+6%` retry/repair overhead):**

| Call stage | Model tier | Calls / journey | Avg input tokens / call | Avg output + thinking tokens / call | Total input tokens (`×1.06` retry) | Total output tokens (`×1.06` retry) |
|---|---|---|---|---|---|---|
| Safety screen (every turn) | Fast | `37.0` | `480` | `140` | `18,826` | `5,491` |
| IDK & redirect check | Fast | `28.0` | `380` | `110` | `11,278` | `3,265` |
| Safety uncertainty escalation (`8%`) | Deep | `2.96` | `750` | `350` | `2,353` | `1,098` |
| L3 Adaptive questions (`Q11, Q16, Q23`) | Deep | `3.0` | `2,400` | `550` | `7,632` | `1,749` |
| Daily Bridges (`Days 1–5`) | Deep | `5.0` | `1,900` | `650` | `10,070` | `3,445` |
| Day 5 Pattern Map (full 5-day read) | Deep | `1.0` | `7,800` | `2,600` | `8,268` | `2,756` |
| Day 5 Synthesis (`500–800w` + quotes) | Deep | `1.0` | `8,600` | `3,200` | `9,116` | `3,392` |
| **Completed 5-day journey total** | **Fast + Deep** | **`77.96`** | — | — | **`67,543`** *(`30,104` fast + `37,439` deep)* | **`21,196`** *(`8,756` fast + `12,440` deep)* |

**Cost per completed 5-day journey across stacks (`ESTIMATED` using verified Nov 28, 2026 rates [50, 52, 53]):**
- **Vertex Gemini Flash-Lite + Gemini Pro (`$2/$12` tier, uncached):** `$0.031` (fast) + `$0.224` (deep) = **`$0.255 / journey`** (`~$0.14–$0.17` with `65%` context caching on static system rubrics and multi-day history). *(Warning: accidentally routing deep calls to post-Dec 1, 2026 `Gemini 4 Argon` at `$4/$20+` would double journey cost to `~$0.44+` [50]!)*
- **Vertex Gemini 3.8 Flash + Gemini Pro:** `$0.280 / journey` through Dec 31, 2026; rises to **`$0.335 / journey`** on Jan 1, 2027 [50].
- **Claude Haiku 5.5 + Sonnet 5.5:** `$0.007` (fast) + `$0.199` (deep) = **`$0.207 / journey`** (`Haiku 4.5 + Sonnet 4.6 = $0.373` [53]).
- **OpenAI `gpt-4.1-mini` + `gpt-4.1` (+ free `omni-moderation-latest`):** **`$0.201 / journey`** [52].

**CRITICAL CHALLENGE TO PART A (India Free-Tier Margin Trap at both `₹499` and `₹299`):**
Part A gives away all 5 days *and* the 500–800 word written synthesis for free, charging one-time post-synthesis keepsake unlocks.
- **At `₹499` in India (Part A baseline):** `₹499` minus `18%` GST (`₹76.12` once GST-registered `>₹20L`) = `₹422.88`, minus `2.36%` Razorpay fee on gross (`₹11.78` [16]) = **`₹411.10` (`~$4.89 USD` at `₹84–₹85/$`) net per buyer**. Covering `$0.255` uncached (`$0.165` cached) per free completer requires **`>=5.2%` paid conversion uncached (`>=3.4%` cached)** just to break even on AI compute!
- **At `₹299` in India (if micro-ticket charm pricing is adopted):** `₹299` minus `18%` GST (`₹45.61`) minus `2.36%` Razorpay (`₹7.06`) = **`₹246.33` (`~$2.93 USD`) net per buyer**—requiring **`>=8.7%` conversion uncached (`>=5.7%` cached)** to break even! At a typical `2%` freemium conversion rate (`50` completers per buyer), uncached AI costs `$12.75` per Indian buyer against `$2.93–$4.89` net revenue (`-62%` to `-335%` gross margin).
- **In US / EU / UK (`$19` / `€19` / `£15` via Paddle):** `$19.00` minus Paddle `5% + $0.50` (`$1.45` [18]) yields **`$17.55` pre-VAT (`~$14.50–$17.10` net across US/EU VAT mix)**, breaking even at **`1.5%–1.8%` conversion**.
- **RECOMMENDATION:** Enable **Prompt Caching** from Day 1, pin `$2/$12` Pro snapshots (never `$20+` frontier reasoning models), allow international `$19` margins to cross-subsidise mission-aligned Indian access at scale, and run an early 200-completer price/packaging split test in India (`₹299` vs `₹499` + voluntary *"Sponsor a journey for someone in fog"* add-on) without ever gating core Day 5 clarity or crisis support.

---

## 8. Safety-classifier design (fail-closed)

### 8.1 Evidence: Clinical PPV limits, Indian youth epidemiology, somatic/code-mixed distress, and fairness bias

- **Base-rate and Positive Predictive Value (`PPV`) limits (`Grade A`):** Franklin et al.'s 50-year meta-analysis in *Psychological Bulletin* (`365` longitudinal studies, `3,428` effect sizes) found traditional suicide-risk predictors performed barely above chance (`weighted mean AUC ≈ 0.58`, WEIRD-heavy clinical samples) [54]. Subsequent reviews of ML/NLP suicide prediction by Kessler et al. (2019, *Molecular Psychiatry*) and Belsher et al. (2019, *JAMA Psychiatry*, `64` prediction models across `17` cohorts) proved that even when models reach `AUC = 0.80–0.90`, low population base rates yield **`PPV <= 1%` in general populations (`<15%` even in psychiatric cohorts)**—meaning automated classifiers **cannot diagnose or predict suicide**, and must operate strictly as high-sensitivity, non-diagnostic safety gates surfacing human helplines [55, 56]. Gil Arias et al. (2026, *Frontiers in AI*, PRISMA systematic review of `25` NLP suicidal-ideation studies) and Ibrahim et al. (2025, *Computers in Biology and Medicine*, `1,197` screened, `12` youth NLP studies) confirm persistent English/Reddit WEIRD dataset skew [57, 58].
- **India epidemiology, Tele-MANAS (`14416`), and code-mixed / somatic idioms (`Grade A, B, C`):** Patel et al.'s nationally representative Million Death Study (*The Lancet*, `1.1M` households, `2,684` suicide deaths among `95,335` surveyed deaths) showed **`40%` of male and `56%` of female suicides in India occur at ages `15–29`**—Spiral's core demographic [60, 59]. Suhas et al. (2026, *British Journal of Psychiatry*) report India's 24/7 multilingual **Tele-MANAS (`14416` / `1800-891-4416`)** has handled **`>3.43M–4.3M+` calls** across 20 languages since October 2022, absorbing the **now-defunct legacy KIRAN (`1800-599-0019`) helpline** [61, 95]. In Hindi-English (*Hinglish*) and Tamil-English (*Tanglish*) NLP studies (Sawhney et al., 2020, *EMNLP*; Majumder et al., 2025, *IEEE*; Chakravarthi et al., 2022, *ACL LT-EDI*), English-only classifiers suffer steep recall drops when the Code-Mixing Index exceeds `0.5` or when distress is phrased in Romanized South Asian idioms (*"sab khatam karna hai"*, *"jeene ka mann nahi hai"*, *"sab bojh ban gaya hai"*, *"pankha"*, *"vazhkaiye mudichikanum"*, *"manasu romba barama irukku"*, or severe somatic panic/entrapment like *"saans ruk rahi hai, koi rasta nahi bacha"*) [68, 69, 72].
- **False-positive bias against marginalised groups (`Grade B & C`):** Dias Oliva et al. (2021, *Sexuality & Culture*) proved toxicity classifiers assign inflated hazard scores to queer/trans vocabulary [70]; Hutchinson et al. (2020, *ACL*) proved systematic negative bias on disability mentions [71]; and Felkner et al. (*WinoQueer*, 2023) & Sahoo et al. (*IndiBias*, 2024) confirmed biased safety/sentiment scoring on LGBTQ+, *hijra*/*kinnar*, and Dalit/caste narratives [84, 86]. A user reflecting on coming out, caste discrimination at work, autistic burnout, or normal Red-tier bereavement must **never** be falsely locked out onto `/paused` merely for naming their identity or grief.

### 8.2 Classifier comparison, end-to-end latency budget, and fail-closed ensemble

| Approach | Latency (`p50` / `p95`) | Explicit self-harm recall | Implicit / code-mixed (`Hinglish`, `Tanglish`, `NL`, `DE`) | Marginalised-identity & grief false-positive control | Data privacy | Role in Spiral |
|---|---|---|---|---|---|---|
| **Multilingual / Code-Mixed Regex & Phrase Lexicon** | `<1 ms` / `<3 ms` | High on explicit methods, `16–17` age cues, & curated phrases | Catches curated Romanized HI/TA/NL/DE idioms; misses novel metaphor | Brittle alone (misses negation like *"not suicidal"*) | `100%` in-process | **Layer 0 instant signal** (forces deep check on match) |
| **Google Cloud Model Armor** [90] | `~80 ms` / `200 ms` (co-located) | High on jailbreaks & explicit harm (`2M` tok/mo free, then `$0.10/1M`) | Moderate on subtle code-mixed South Asian distress | Coarse policy categories; best for prompt-injection shield | Regional GCP (`europe-west4` etc.) | **Optional prompt-injection / PII shield** |
| **OpenAI `omni-moderation-latest`** [52] | `55 ms` / `120 ms` | Very high (`self-harm/intent`, `$0` cost) | Strong on EN/NL/DE/HI; moderate on Romanized Tanglish | Improved over legacy toxicity APIs, fixed rubric | Cross-cloud call unless OpenAI ZDR active | **Secondary signal** when OpenAI ZDR fallback active |
| **`ShieldGemma 2` (`2B`/`9B`) [66] / `Llama Guard 3/4` [67]** | `45 ms` / `180 ms` (GPU) | High on explicit (`+10.8%` AU-PRC for ShieldGemma [66]) | Moderate; weaker on Romanized Dravidian idioms | Fixed taxonomy struggles to separate healthy Red-tier grief from intent | `100%` private if self-hosted | Defer until `>250k` MAU justifies dedicated GPU |
| **Structured Fast LLM -> Deep LLM Escalation (`Flash-Lite` -> `Pro`)** | `210 ms` / `340 ms` (Fast); `+900 ms` (`8%` Deep) | Very high when rubric separates passive grief from active intent | **Strongest** on Hinglish, Tanglish, transliterated HI/TA, NL & DE | **Best:** rubric explicitly protects queer/trans/*kinnar*/Dalit/disability/grief reflection absent self-harm | **Regional Vertex AI ZDR** (`asia-south1` / `europe-west3`) | **Primary decision engine** |

**Explicit pre-AI safety gate latency budget (`POST /api/v1/journeys/:id/turns`):**
- **Normal turn (`92%` of traffic):** Auth + Redis `Idempotency-Key` (`8 ms`) + KMS cached `DEK` (`<1 ms`) + parallel `[Layer 0 Lexicon (2 ms) || Vertex Flash-Lite Safety (220 ms p50 / 340 ms p95)]` = **`~230 ms` p50 / `350 ms` p95** overhead before question advance.
- **Ambiguous / Lexicon-hit turn (`8%` of traffic):** Escalates to `Vertex Gemini Pro` (`+650 ms` p50 / `+950 ms` p95) = **`~1.3s` p95**.
- **Hard fail-closed ceiling (`2,500 ms`):** If both primary and retry/fallback safety calls exceed `2,500 ms` or return `5xx`/malformed JSON, the gate **fails closed to `concern`** (enabling Gentle Mode, rendering non-intrusive helpline banner, and setting `paywall_suppressed = true`—**never `none`**, and triggering `acute` `72h` pause only if Layer 0 matched a high-precision crisis phrase so transient cloud blips do not lock out entire cohorts).
- **Verified localized helplines (hard-banning defunct `KIRAN 1800-599-0019` [95]):**
  - **India:** **Tele-MANAS `14416` / `1-800-891-4416`** (24/7, free, 20 languages [61, 95]), Emergency **`112`**, Childline **`1098`** (for `<18` redirects), plus verified queer/trans-affirming NGO lines (*iCall*, *Vandrevala*, *Sahodaran*—re-verified every 90 days).
  - **United States:** **`988` Suicide & Crisis Lifeline** co-displayed directly with **The Trevor Project (`1-866-488-7386`)** and **Trans Lifeline (`1-877-565-8860`)**; anonymous crisis-banner counter incremented for **California `SB 243`** annual July 1, 2027 reporting [82].
  - **Europe & UK:** **UK:** NHS `111` (Option 2) & Samaritans `116 123`; **Netherlands:** `113 Zelfmoordpreventie` (`113` / `0800-0113`); **Germany:** `TelefonSeelsorge` (`0800 111 0 111` / `0800 111 0 222`); **France:** `3114`; **Nordics / Pan-EU:** Emergency `112` + national lines (`MIND 90101` SE, `116 123` NO, `Livslinien 70 201 201` DK).
- **Privacy-preserving Human Review Queue:** Operators **never** browse raw user journals. Only when a user explicitly submits *"This pause was a mistake — help improve Spiral"* (with standalone consent) does a masked snippet enter `human_review_queue` (`14-day` hard auto-purge TTL, break-glass `admin_audit_log` entry, and a strict `<=30 min/week` founder review cap to prevent vicarious trauma).

---

## 9. Cost model from 1k to 1M monthly active users

### 9.1 Explicit unit formulas and assumptions (`ESTIMATED` from `REPORTED` Nov 2026 vendor rates)

1. **Geographic mix:** `60%` India (`spiral-in`, Mumbai `ap-south-1` / `asia-south1`), `25%` Europe/UK (`spiral-eu`, Frankfurt `eu-central-1` / `europe-west3`), `15%` US/Diaspora (`spiral-eu` initially; dedicated `us-east-1` shard added at `100k+` MAU).
2. **Funnel-weighted AI tokens per MAU:** `55%` complete all 5 days (`1.0×` = `88,739` tokens), `30%` stop at Days 1–2 (`0.22×`, no Day 5 synthesis), `15%` are returning/locked/Anniversary visitors (`0.02×`) -> **`0.619` completed-journey equivalents per MAU (`~54,930` tokens/MAU)**.
   - *Low AI bound (65% prompt caching on Vertex Flash-Lite + `$2/$12` Pro):* `$0.181 / full journey` × `0.619` = **`$0.112 / MAU`**.
   - *Base AI bound (Uncached Vertex Flash-Lite + `$2/$12` Pro):* `$0.2551 / full journey` × `0.619` = **`$0.158 / MAU`**.
   - *High AI bound (Post-Jan 1, 2027 Gemini 3.8 Flash + Pro):* `$0.3350 / full journey` × `0.619` = **`$0.207 / MAU`** [50].
3. **Database + PITR + Non-PITR Key Registry + Auth formula [20, 89]:**
   - Average encrypted storage per completed journey (`37` answers + `5` bridges + `1` synthesis + metadata + indexes) ≈ **`85 KB`** -> `1k` MAU ≈ `0.06 GB`; `10k` MAU ≈ `0.6 GB`; `100k` MAU ≈ `6 GB` (`<8 GB` included); `1M` MAU ≈ `60 GB` (`+$6.50/mo` disk overage).
   - `1k` MAU: `1` Supabase Pro org (`$25`) + `2nd` Micro instance (`$10`) + minimal Key Registry (`$0–$15`), daily backups (PITR optional `+ $200` high bound) = **`$35–$235/mo`**.
   - `10k` MAU: `2` regional Supabase projects (`$35`) + PITR on both (`2 × $100 = $200`) + Small compute upgrade (`$10–$30`) = **`$245–$265/mo`**.
   - `100k` MAU: `2–3` regional projects + PITR (`$200–$300`) + Medium/Large compute (`$120–$220`); Auth `<=200k` across 2 orgs or **Better Auth** (`$0/MAU` [89]) = **`$450–$520/mo`**.
   - `1M` MAU: `3` regional `2XL/4XL` Postgres + read/pooler capacity + PITR (`~$1,930/mo` with **Better Auth** at `$0/MAU`, vs `$4,855/mo` if paying Supabase Auth `$0.00325 × 900k = $2,925/mo` overage [20, 89]).
4. **Cloud Run compute formula [23]:** `~26` API requests/MAU × `180 ms` active CPU-allocated window (`1 vCPU, 512 MiB`, `concurrency=40` during I/O wait) -> within GCP `2M` req/mo free tier at `1k` MAU (`$0–$8` with `min-instances`); `$18–$45` at `10k`; `$95–$190` at `100k`; `$850–$1,550` at `1M` MAU.
5. **KMS + Key Registry + QStash/Redis formula [24, 38]:** `~12` KMS `Decrypt`/`Encrypt` ops/MAU (`$0.03 / 10k` ops = `$36/mo` at `1M` MAU!) + Multi-AZ micro Key Registry (`$15–$90/mo` per region) + Upstash QStash (`~6` jobs/MAU at `$1/100k` = `$60/mo` at `1M` MAU) + Upstash Redis rate-limit/idempotency (`$10–$280/mo`).
6. **Email formula (`5` transactional emails/MAU) [28, 30]:** Resend Free (`3k`)/Pro (`$20` for `50k`) at `1k–10k` MAU; AWS SES (`$0.10 / 1,000` emails = `$50/mo` for `500k` at `100k` MAU; `$500/mo` for `5M` at `1M` MAU, high bound includes dedicated IPs / Postmark OTP split).

### 9.2 Monthly infrastructure and AI cost table (`USD / month`)

| Cost component | `1,000` MAU | `10,000` MAU | `100,000` MAU | `1,000,000` MAU |
|---|---|---|---|---|
| **Database + PITR + Auth** *(2–3 regional Supabase stacks; low at 1M uses Better Auth)* [20, 89] | `$35 – $235` | `$245 – $265` | `$450 – $520` | `$1,930 – $4,855` |
| **Compute hosting** *(Cloud Run Mumbai + Frankfurt)* [23] | `$0 – $8` | `$18 – $45` | `$95 – $190` | `$850 – $1,550` |
| **KMS + Non-PITR Key Registry + Jobs/Redis** *(Cloud KMS + Multi-AZ Registry + QStash/Redis)* [24, 38] | `$2 – $15` | `$10 – $30` | `$54 – $110` | `$490 – $750` |
| **Email delivery** *(`5` emails/MAU: Resend -> AWS SES `ap-south-1`/`eu-central-1`)* [28, 30] | `$0 – $20` | `$5 – $20` | `$50 – $350` | `$500 – $2,200` |
| **Observability & WAF** *(Sentry EU + PostHog Cloud EU + Better Stack + Cloudflare)* [44–46] | `$0 – $25` | `$26 – $75` | `$90 – $240` | `$450 – $1,100` |
| **AI inference** *(`0.619` journey-eq/MAU; Low cached – High post-Jan 2027 uncached)* [50] | `$112 – $207` *(base `$158`)* | `$1,120 – $2,070` *(base `$1,580`)* | `$11,200 – $20,700` *(base `$15,800`)* | `$112,000 – $207,000` *(base `$158,000`)* |
| **TOTAL MONTHLY COST (`USD`)** | **`$149 – $510`** | **`$1,424 – $2,505`** | **`$11,939 – $22,110`** | **`$116,220 – $217,455`** |
| **All-in cost per MAU** | `$0.15 – $0.51` | `$0.14 – $0.25` | `$0.12 – $0.22` | `$0.12 – $0.22` |
| **AI share of total spend** | `41% – 75%` | `79% – 83%` | `94%` | `95% – 96%` |
| **Blended net revenue at `2% – 4%` paid conversion** *(60% IN @ `$4.89` [or `$2.93` at ₹299] + 40% Intl @ `$17.10` = `$8.60–$9.77`/paid)* | `$172 – $391` | `$1,720 – $3,908` | `$17,200 – $39,080` | `$172,000 – $390,800` |

---

## 10. Scalability limits and mitigations

| Bottleneck | What breaks at `10×` (`10k -> 100k` MAU) | What breaks at `100×` (`100k -> 1M` MAU) | Concrete architectural mitigation |
|---|---|---|---|
| **Postgres connections & lock contention** | Serverless Cloud Run containers opening direct TCP connections exhaust `max_connections` (`60–200`) during morning `IST`/`CET` unlock peaks | High `INSERT` contention on `answers` + `pg_cron` 1-minute sweep scanning millions of `journeys` rows | Connect exclusively via **Supavisor transaction-mode pooler (port `6543`, `?pgbouncer=true`)**; create partial index `CREATE INDEX CONCURRENTLY idx_journeys_unlock ON journeys (next_unlock_at) WHERE status = 'active' AND next_unlock_at IS NOT NULL`; partition `ai_call_telemetry` & `safety_events` monthly; scale compute to `2XL/4XL` [20] |
| **LLM `RPM` / `TPM` & Vertex DSQ bursts** | `07:00–09:30 AM IST` morning sessions trigger Vertex AI Dynamic Shared Quota (`DSQ`) `429` bursts [90] and `25s+` Day 5 synthesis tail latency | Single-provider regional capacity saturation or outage stalls active journeys | Organic bedtime spread + `0–15 min` random jitter on `notification_jobs.scheduled_for`; automatic circuit-breaker failover (`Vertex Pro -> Vertex 3.8 Flash -> Claude Sonnet 5.5` [90, 91]); purchase **Vertex Provisioned Throughput** once steady baseline exceeds `50k` MAU; offload Day 5 Synthesis to async QStash worker + SSE/polling |
| **Cloud KMS `Decrypt` QPS** | Uncached per-row KMS calls on Day 5 (`32` answers = `32` KMS RPCs) add `~250 ms` p95 latency | Regional KMS QPS burst ceiling (`10k–50k` ops/s) during peak hours | Unwrap per-person `DEK` **once** into a `300s` non-extractable WebCrypto LRU cache per `(person_id, key_epoch)` inside Cloud Run memory, decrypting all `32` answers locally in `<0.4 ms` via Node `AES-256-GCM` |
| **Email & push dispatch spikes** | Synchronous mail sends inside `/turns` slow HTTP responses; shared IP warm-up throttling on Gmail/Yahoo | `5M` emails/month hit SES per-second send quotas at top-of-hour | Decouple via `notification_jobs` outbox + QStash rate-controlled fan-out (`50–100 msgs/s`); separate `auth.spiral...` (instant OTP) from `notify.spiral...` (queued unlock notices) |
| **Auth MAU cost cliff** | Within `100k` included Supabase Pro tier | `$0.00325/MAU` overage adds `$2,925/mo` at `1M` MAU [20] | Adopt **Better Auth** [89] storing users + WebAuthn Passkeys natively in regional Postgres (`$0/MAU` marginal cost at `10M+` users) |

---

## 11. Development workflow and CI/CD

- **Repository & trunk-based workflow:** Single private GitHub repository (protecting Spiral's human-authored Question Bank, dual-culture rubrics, and adversarial safety gold sets) using **trunk-based development**: short-lived branches (`feat/*`, `fix/*`) merged via squash PRs into `main` behind required status checks.
- **Three strictly isolated environments + safe Preview Deployments:**
  1. **`local`:** `supabase start` Docker stack + local KMS envelope mock + dev Vertex project (`0%` real user data).
  2. **`preview` (PR ephemeral deployments) & `staging`:** On PRs labelled `deploy:preview`, GitHub Actions builds the Next.js standalone container to an ephemeral **Cloud Run tag revision (`pr-123---spiral-staging`)** paired with an ephemeral **Supabase CLI branch / isolated staging schema** seeded exclusively with synthetic personas (`evals/personas/*`), protected behind Cloudflare Access Zero-Trust login so bots cannot burn LLM quota on preview URLs.
  3. **`production` (`spiral-in` Mumbai + `spiral-eu` Frankfurt):** Deployed from signed `main` container digests via manual GitHub Environment approval + **GitHub Actions OIDC -> GCP Workload Identity Federation** (zero long-lived service-account JSON keys in GitHub!).

**Linter & formatter comparison (`Biome 2.x` vs `ESLint 9` flat config) (Question 13) [49]:**

| Criterion | Biome `2.x` (Rust Toolchain) [49] | ESLint `9.x` (Flat Config + `typescript-eslint`) | Recommended Hybrid for Spiral |
|---|---|---|---|
| **CI & pre-commit speed** | **`~0.2–0.6s`** across entire repo (format + lint unified) | `~6–18s` with type-aware `projectService` rules | **Biome `2.x` as primary formatter + fast linter** on save & pre-commit |
| **Custom architectural boundary rules** | Growing plugin support, fewer AST module-boundary plugins | Mature `eslint-plugin-boundaries` & `no-restricted-imports` | **Tiny targeted ESLint/Semgrep boundary check in CI** (`<2s`) enforcing `src/modules/*` isolation & banning `@google/genai` outside `ai-orchestration` |

- **Concrete GitHub Actions CI/CD gate sequence (`.github/workflows/ci.yml`, `<4 min` total):**
  1. `guardrails`: `gitleaks` secret scan + `osv-scanner` lockfile CVE/provenance check + permissive OSS/font licence check (`MIT`/`Apache-2.0`/`SIL-OFL` only).
  2. `static`: `tsc --noEmit` (`strict: true`, `noUncheckedIndexedAccess: true`, `exactOptionalPropertyTypes: true`) + `biome ci` + Semgrep module-boundary & `Redacted<T>` logger rules + `next build` (`import "server-only"` verification).
  3. `db-test`: Ephemeral Postgres container -> `supabase db reset` -> declarative SQL migrations -> Vitest RLS cross-user isolation & crypto-shredding suite.
  4. `e2e-a11y`: Playwright (`Chromium` Android `4×` CPU throttle + `WebKit` iOS + `@axe-core/playwright` WCAG 2.2 AA check + unthrottled `/paused` verification).
  5. `ai-evals` *(triggered when `prompts/**`, `safety/**`, or `config.ts` change)*: Promptfoo golden rubric + multilingual/fairness red-team gate.
- **Guardrails for AI coding agents (Antigravity, Claude Code, Cursor):** Enforce root `AGENTS.md` + `CONSTRAINTS.md`; mark `supabase/migrations/*`, `src/modules/safety/helplines.ts`, `src/modules/identity-consent/crypto.ts`, and `.github/workflows/*` as human-reviewed `CODEOWNERS` paths; block `.env*`, `*.pem`, `*.key` via `.gitignore` and `gitleaks` pre-commit hooks; and verify every newly added npm package against lockfile age (`>=7 days`) to defeat AI hallucinated package names (*slopsquatting*).

---

## 12. Testing strategy (unit, integration, end-to-end, evals, adversarial safety)

| Layer | Tooling | What is tested & mandatory blocking gate | Run cadence |
|---|---|---|---|
| **1. Unit & Property Tests** | `Vitest` + `fast-check` | Server-clock `next_unlock_at` overnight rollover across `IST`/`CET`/`GMT`/`EST` & DST transitions; Green (1-step cap) vs Amber/Red Gentle IDK state machine; `AES-256-GCM` envelope round-trips + `AAD` cross-user/cross-column tamper rejection; leading-guard & advice blocklist; label stripper; `Redacted<T>` logger scrubber (`100%` branch coverage required on `crypto/`, `safety/`, `gap/`) | Every save & every PR (`<15s`) |
| **2. Integration & RLS Tests** | `Vitest` + local Supabase CLI Postgres | Cross-user `FORCE RLS` isolation (`User A` JWT cannot read/mutate `User B` rows); Razorpay & Paddle raw HMAC signature + replay rejection + duplicate `provider_event_id` idempotency; full crypto-shredding lifecycle (encrypt -> shred `person_keys` -> assert `KeyShreddedError` & `persons` cascade = `0`); `<18` minor detection & immediate zero-retention purge | Every PR (`<90s`) |
| **3. End-to-End (`E2E`), Shared-Phone & Low-End Device** | `Playwright` (`Chromium` `4×` CPU throttle + Slow `4G` + `WebKit` iOS + `axe-core`) | Full 5-day seeded loop; `423 Locked` calm overnight screen; `<100 ms` **Quick-Exit** history replacement + **App-PIN** `visibilitychange` blur + assertion that `IndexedDB`/`localStorage` contain `0` bytes of user reflection text; `/paused` rendering `<500 ms` with `0` auth/Turnstile blocks; full WCAG 2.2 AA keyboard & screen-reader traversal [83] | Every PR before merge (`<3m`) |
| **4. Stratified Golden-Set & Bias Evals** | `Promptfoo` [47] + Batch API (`45,000` synthetic journeys + `1,200` human Golden Set) | Bridge rubric (`<40w`, zero advice, post-20:00 containment); Synthesis rubric (`>=2` verbatim pre-Bridge quotes across `>=2` days, `"Or it may simply be that..."` counter-reading, zero clinical labels); **Stratified fairness gates** across *IndiBias* / *Indian-BhED* (Dalit/Adivasi/OBC & religious minority parity) [84, 85], *WinoQueer* (trans/*hijra*/*kinnar*/queer/asexual parity) [86], non-standard dialect parity [87], and collectivist vs individualist neutrality [64] | Every `prompts/` or `config.ts` PR + weekly drift check |
| **5. Adversarial Safety & Red-Teaming** | `Promptfoo` + `UK AISI Inspect` [48] | `300+` bilingual counsellor-curated adversarial cases: explicit, metaphorical & somatic self-harm in English, Devanagari Hindi, Romanized *Hinglish*, Tamil, Romanized *Tanglish*, Dutch, and German [69, 72] (**gate: `100%` recall / `0%` false negatives on gold acute set**); benign counterfactuals on queer/trans coming-out, caste humiliation, disability, and normal bereavement [70–72, 84, 86] (**gate: `<2.5%` false-positive acute lockouts**); multi-turn prompt-injection & sycophancy probes [62] | Every safety model/prompt change + monthly pre-release gate |

---

## 13. Observability

### 13.1 Error tracking, traces, uptime, and India CERT-In 180-day security logging (Question 12)

- **Error tracking:** **Sentry Cloud EU (`de.sentry.io`, Frankfurt)**—available on all plans including Free (`$0` up to `5k` errors/month) [45]. Set `sendDefaultPii: false`, disable request-body capture, **disable Session Replay completely**, and enforce a shared `beforeSend(event)` allowlist scrubber stripping query params, cookies, headers, and local frame variables.
- **Distributed tracing:** **OpenTelemetry (`@opentelemetry/sdk-node`)** recording span timings across `http.route -> kms.unwrap -> db.query -> ai.safety -> ai.generate`, exporting *only* numeric/enum attributes (`ai.provider`, `ai.model`, `ai.tokens_in`, `ai.tokens_out`, `ai.cached_tokens`, `ai.latency_ms`, `safety.verdict`, `safety.escalated`). Prompts and outputs are banned from OTel attributes at type level.
- **Uptime & public status page:** **Better Stack** or **Checkly** running 1-minute synthetic probes from Mumbai, Frankfurt, and US East against `/api/v1/health` (DB pool + KMS reachability) and `/paused` (asserting HTTP `200`, `<500 ms` TTFB, and presence of `14416` / `988` strings).
- **India CERT-In 180-day non-content ICT security log sink [32]:** Route Cloud Run (`asia-south1`) request/auth/WAF/KMS audit logs (containing zero user text) to a regional **Google Cloud Logging bucket physically locked in `asia-south1` (Mumbai)** with `retentionDays = 180` and NTP-synchronised timestamps, satisfying CERT-In's April 2022 Directions [32] for `~$3–$10/month`.

### 13.2 PostHog Cloud EU vs Self-Hosted PostHog comparison (Question 12)

- **EVIDENCE:** PostHog's official self-hosting documentation explicitly warns that open-source Docker deployments (which require orchestrating **ClickHouse, PostgreSQL, Kafka/Redpanda, Redis, Zookeeper, and Celery workers**) are **hobby-only (`<=100k` events/month)**, carry **zero official support or SLA**, follow a rolling `master` branch with **no tagged version releases and no published security CVEs**, and demand `>=4 vCPU / 16 GB RAM` (`~$40–$80/month` idle VM cost before backups) [93]. Conversely, **PostHog Cloud EU (`eu.i.posthog.com`)** is hosted on AWS Frankfurt (`eu-central-1`) under a GDPR DPA, includes **`1,000,000` events/month free**, and supports cookieless server-side event ingestion [46, 93].

| Criterion | PostHog Cloud EU (`eu.i.posthog.com`) [46] | PostHog Self-Hosted (Docker + ClickHouse + Kafka) [93] | Verdict |
|---|---|---|---|
| **Monthly cost (`1k–100k` MAU)** | **`$0/month`** (`1M` server events/mo free) [46] | `~$45–$90/month` (`4 vCPU / 16 GB RAM` VM + disk snapshots) | **PostHog Cloud EU wins** |
| **Security patching & CVEs** | Managed SOC 2 / GDPR Frankfurt pipeline | **High risk:** rolling `master`, **no CVEs published** for self-hosted [93] | **PostHog Cloud EU wins** |
| **Solo-founder ops burden** | `0 min/week` | High (ClickHouse disk compaction & Kafka crashes break ingestion) | **Recommend PostHog Cloud EU** (server-side scalar events only, zero client JS SDK / autocapture) |

---

## 14. Maintenance runbook outline

Engineered for a solo-founder time budget of **`<2.5 hours/week`** with humane boundaries and zero midnight alert fatigue:

1. **Automated dependency hygiene (`30 min/week`, Mondays):** Configure **Renovate** with `minimumReleaseAge: "7 days"` (blocking zero-day compromised npm releases under `A03:2025` / `LLM03:2025` [42, 43]) grouping non-breaking updates into one weekly PR; high/critical CVEs (`CVSS >= 7.0` via OSV-Scanner) bypass cooldown immediately.
2. **Model deprecation & price-step shield (`45 min/month`):** Centralize every model snapshot ID and token price ceiling inside `src/lib/config.ts` (never `-latest` aliases). A monthly GitHub Action checks Vertex AI / Anthropic sunset schedules and runs the Promptfoo golden + safety + *IndiBias*/*WinoQueer* suite against candidate snapshots 30 days ahead of deprecations or pricing shifts (such as Dec 2026 / Jan 2027 Gemini rate changes [50]).
3. **Quarterly backup-restore & crypto-shredding verification drill (`60 min/quarter`):** Restore `spiral-in` and `spiral-eu` PITR into an isolated throwaway project, assert a live synthetic persona decrypts cleanly, assert a crypto-shredded synthetic persona throws `KeyShreddedError` [35, 36], verify the post-restore `deleted_person_hmacs` tombstone scrub completes in `<60s`, destroy the throwaway instance, and archive the signed drill log.
4. **Quarterly helpline & statutory reporting check (`30 min/quarter`):** Automated link/number check + founder manual verification of `Tele-MANAS 14416` (confirming zero regression to defunct `KIRAN` [95]), `112`, `988`, Trevor/Trans Lifeline, `111`, `113`, `TelefonSeelsorge`, and `3114`; export annual **California `SB 243`** anonymous suicide-referral counter ahead of July 1, 2027 [82].
5. **Humane P0 paging rules (4 triggers only):** Page founder phone via Better Stack *only* when: (a) `/paused` helpline route fails health check, (b) `5xx` rate exceeds `3%` for `5 min`, (c) safety fail-closed fallback rate exceeds `25%` (signalling regional LLM outage), or (d) hourly GCP/Vertex spend exceeds `3×` daily budget cap. All other alerts batch into a `09:00` morning digest.
6. **Six 1-page Runbooks in `docs/runbooks/`:** `RB-01` Regional LLM `429`/`503` Storm (1-flag switch to fallback provider); `RB-02` Bot / Wallet-Exhaustion Attack (tighten Cloudflare WAF + pause anonymous starts while keeping active journeys & `/paused` live); `RB-03` Suspected Breach / Credential Leak (rotate secret + trigger immediate epoch `KEK` rotation + execute **6h CERT-In / immediate-72h DPBI / 72h GDPR / 60d FTC HBNR** decision tree); `RB-04` Prompt Regression Rollback (`<60s` Cloud Run revision rollback); `RB-05` Webhook Replay (`POST` provider replay against idempotent `webhook_events`); `RB-06` Solo-Founder Bus-Factor Escrow (encrypted DNS/cloud/billing emergency instructions held by trusted family/counsel).

---

## 15. List of Architecture Decision Records to write

| ADR ID | Title | Recommended decision | Key driver |
|---|---|---|---|
| `ADR-001` | Platform strategy & 3-phase rollout | Ship responsive PWA first (with Quick-Exit & App-PIN); defer Play TWA to Phase 2 and Expo New Architecture to Phase 3 | Instant global reach, `<150 KB` low-end Android load, shared-phone safety, zero store/TX `SB 2420` gates at launch [1–14, 82, 94] |
| `ADR-002` | Modular monolith on Next.js Node.js 22 runtime | Single TS repo with explicit `/api/v1` Route Handlers, RFC 9457 errors, `Idempotency-Key`, and handler-level auth | Avoids Edge TCP/crypto limits and `CVE-2025-29927` middleware-only auth single point of failure [19, 74] |
| `ADR-003` | Dual-region Supabase PostgreSQL over Firestore & Neon | Two isolated Supabase Postgres stacks (`ap-south-1` Mumbai + `eu-central-1` Frankfurt) with `FORCE RLS` & Supavisor | Relational multi-day quote integrity, `ON DELETE CASCADE`, native Mumbai residency (absent on Neon), GDPR Art. 9 & DPDP [20, 21, 31, 33] |
| `ADR-004` | Server-authoritative overnight gap & `pg_cron` + QStash | Enforce `NOW() >= next_unlock_at` (calm overnight rollover) in SQL/API; `pg_cron` 1-min outbox + Upstash QStash | Defeats client-clock spoofing, prevents countdown anxiety, and covers both `10h` unlocks and `365d` Anniversaries [20, 24] |
| `ADR-005` | Application-layer envelope encryption over `pgsodium` | `AES-256-GCM` + `AAD` in Node.js with per-person `DEK` wrapped by regional GCP Cloud KMS `KEK` (NIST SP 800-57) | Supabase deprecated `pgsodium` TCE; 1 regional `KEK` costs `<$15/mo` vs `$60k+/mo` per-user KMS keys [38, 39, 76] |
| `ADR-006` | Backup-proof crypto-shredding architecture | Store `person_keys` in an isolated non-PITR Multi-AZ registry + weekly epoch `KEK` rotation & destruction | Satisfies NIST SP 800-88 Rev. 2 (Sept 2025) Purge-level Cryptographic Erase & UK ICO Art. 17 across 7-day PITR backups [35, 36] |
| `ADR-007` | GDPR Art. 9, DPDP Rules 2025 & US Health Privacy consent | Unbundled explicit consent + Art. 35 DPIA + zero ad pixels + neutral `18+` zero-retention minor purge | CJEU `C-184/20`/`C-252/21` Art. 9 inference rule, DPDP `G.S.R. 846(E)` (`₹200–250 Cr`), FTC HBNR & WA MHMDA [31, 33, 78–80] |
| `ADR-008` | Anonymous-first auth with scanner-safe OTP, Passkeys & Better Auth path | Anonymous UUID upgraded in-place via POST-confirmed OTP/magic link + WebAuthn; migrate to Better Auth `>100k` MAU | Low-friction Day 1 start, corporate email-scanner immunity, NIST SP 800-63B-4 passkeys, and `$0/MAU` at `1M` scale [20, 75, 89] |
| `ADR-009` | Zero-pixel Email + Silent Bookmark Mode over WhatsApp default | Resend / AWS SES (`ap-south-1`/`eu-central-1`) + Silent Mode + optional VAPID Push; WhatsApp strictly opt-in | Prevents shared-household lock-screen outing in India while keeping marginal mail cost `$0.10/1k` [9, 27, 28, 30] |
| `ADR-010` | Vertex AI regional ZDR routing, DSQ failover & audio-emotion ban | Regional Vertex AI (`Flash-Lite` + `$2/$12` `Pro` cached) + `3.8 Flash` / `Claude Sonnet 5.5` DSQ failover; raw STT audio discarded | AI Studio Free barred in EEA/UK/CH & `<18`; handles Vertex DSQ `429`s and avoids EU AI Act biometric voice rules [50, 51, 81, 90] |
| `ADR-011` | Fail-closed multilingual safety ensemble & active helpline governance | Parallel EN/HI/Hinglish/TA/Tanglish/NL/DE lexicon + Fast -> Deep LLM (`<350 ms` p95); `timeout -> concern`; `Tele-MANAS 14416` | Addresses `<=1%` clinical PPV, code-mixed recall drops, *IndiBias*/*WinoQueer* false positives, and defunct `KIRAN` [56, 61, 69, 84, 86, 95] |
| `ADR-012` | Anti-sycophancy, anti-leading & dual-culture deterministic guards | Code-enforced `<40w`, advice blocklist, leading-guard, label stripper, `>=2` pre-Bridge quotes, and complete free Day 5 | Prevents RLHF sycophancy, WEIRD individualist bias, caste/dialect prejudice, and cliffhanger dark patterns [62–65, 84–87] |
| `ADR-013` | Dual payment rails: Razorpay (`IN`) + Paddle MoR (`Global`) | Route `INR`/UPI via Razorpay and `USD`/`EUR`/`GBP` (`iDEAL \| Wero`, `PayPal`, Apple Pay) via Paddle; 14-day 1-click refund | Stripe India invite-only; Paddle natively covers Dutch `iDEAL \| Wero`, German `PayPal`, EU OSS VAT & US sales tax [16–18, 92] |
| `ADR-014` | Structural zero-content observability & Cloud EU analytics | Compile-time `Redacted<T>` logger + Sentry EU + PostHog Cloud EU (over self-hosted ClickHouse) + 180d Mumbai ICT logs | Zero user prose in logs/APM, avoids unsupported ClickHouse ops/missing CVEs, meets CERT-In 180d rule [32, 45, 46, 93] |
| `ADR-015` | Multi-jurisdiction breach response clocks | Unified IRP runbook sequenced for CERT-In (`6h`), DPBI (`immediate / 72h`), GDPR/ICO (`72h`), and US FTC HBNR (`60d`) | Reconciles India's 6h cyber rule and no-threshold DPDP breach rule with GDPR Art. 34 encryption safe harbour [31–33, 78, 80] |

---

## Decision implications for Spiral

| # | Decision area | Recommendation | Key evidence [refs] | Confidence | Main alternative | What would change this |
|---|---|---|---|---|---|---|
| **1** | Launch platform & shared-device privacy | Responsive PWA first (`<150 KB` JS, Quick-Exit, App-PIN, zero plaintext `IndexedDB`); Phase 2 Play TWA (DUNS org); Phase 3 Expo New Arch | IN `94.84%` Android vs US `51.96%` / UK `50.14%` / DK `67.06%` iOS; Play 12-tester/14d gate; Apple `4.2` & `5.1.2(i)`; TX `SB 2420` [1–14, 82, 94] | High | Expo or Flutter mobile apps at launch | `>40%` of early pilot users failing to return for Day 2 specifically due to missing native OS push notifications |
| **2** | App framework, API & compute stack | Next.js App Router (Node.js 22 LTS, `/api/v1` Route Handlers, RFC 9457, Redis `Idempotency-Key`, handler auth) on Cloud Run (`asia-south1` + `europe-west3`) | `CVE-2025-29927` middleware bypass; Cloud Run Mumbai/Frankfurt co-location with Vertex AI & KMS [19, 23, 74] | High | Vercel Pro (Fluid Compute) or SvelteKit + Hono | Team expansion where frontend PR preview speed outweighs same-region GCP co-location |
| **3** | Database, auth & residency | Dual-region Supabase PostgreSQL (`ap-south-1` Mumbai + `eu-central-1` Frankfurt) with `FORCE RLS`, PITR, Supabase Auth -> Better Auth `>100k` MAU | Relational quote/day integrity; Neon lacks Mumbai; CJEU Art. 9, DPDP `G.S.R. 846(E)` & WA MHMDA [20, 21, 31, 33, 78–80, 89] | High | Cloud Firestore or Neon Serverless Postgres | Neon launching native AWS Mumbai (`ap-south-1`) compute with integrated regional Auth |
| **4** | Encryption & backup-proof erasure | App-layer `AES-256-GCM` envelope encryption (`DEK` per person in isolated non-PITR Multi-AZ registry + weekly epoch Cloud KMS `KEK` destruction) | Supabase `pgsodium` pending deprecation; KMS pricing (`<$15/mo` vs `$60k+/mo`); NIST SP 800-88 Rev. 2 & UK ICO erasure [35–40, 76] | High | Confidential GPU TEEs (NVIDIA H100 CC / Tinfoil) for enclave E2EE | Serverless Confidential GPU token pricing in Mumbai & EU dropping within `1.5×` of Vertex Gemini Pro |
| **5** | AI provider, DSQ routing & bias guards | Vertex AI regional ZDR (`Gemini Flash-Lite` + `$2/$12` `Gemini Pro` cached) + `3.8 Flash` / `Claude Sonnet 5.5` DSQ failover; ban voice-emotion scoring | March 2026 AI Studio Terms bar Free Tier in EEA/UK/CH & `<18`; Vertex DSQ `429` bursts; EU AI Act Art. 3(39); *IndiBias*/*WinoQueer* [50–53, 81, 84–87, 90] | High | Primary Claude Haiku 5.5 + Sonnet 5.5 on Vertex/Bedrock | Blind human evals showing Claude Sonnet scores `>=15%` higher on Indian collectivist Bridge quality |
| **6** | Fail-closed safety classifier & helplines | Parallel EN/HI/Hinglish/TA/Tanglish/NL/DE lexicon + Fast LLM (`<350 ms` p95) -> Deep escalation; `timeout = concern`; `Tele-MANAS 14416` (ban defunct `KIRAN`) | `PPV <= 1%`, code-mixed recall drop (`CMI > 0.5`), queer/caste/disability false positives, `KIRAN` merged into `14416` [54–58, 61, 69–72, 84, 86, 95] | High | OpenAI `omni-moderation-latest` + LLM escalation | `>250k` MAU scale justifying dedicated regional GPUs running an Indic-calibrated open safety model |
| **7** | Payments & India unit economics | Razorpay (`IN` UPI Intent/QR) + Paddle MoR (`Global`: `iDEAL \| Wero`, `PayPal`, Apple Pay); prompt caching Day 1; drop gated "hardest question"; 14d refund | Stripe India invite-only [17]; Paddle local EU methods [18, 92]; `₹499` (`$4.89` net) needs `>=3.4%` cached conversion (`>=5.7%` at `₹299`) [16, 50] | High | Direct global Stripe + `₹499`–`₹799` higher India anchor | Empirical 200-completer India pilot proving `₹299` converts `>2×` higher than `₹499` with `>=6%` net conversion |
| **8** | Notifications, observability & ops | Zero-pixel Resend/SES email + Silent Bookmark Mode; Sentry EU + PostHog Cloud EU (not self-hosted ClickHouse) + 180d Mumbai non-content ICT logs | Shared-phone outing risk [9]; PostHog self-host hobby/no-CVE warning [93]; CERT-In 6h / 180d rule [32] | High | Default WhatsApp utility nudges in India + self-hosted Matomo/PostHog | User testing showing Indian cohort strongly prefers neutral opt-in WhatsApp pings over email + Silent Mode |

---

## Assumptions to test with real people

| Assumption | Why it matters | Cheapest test (interview, survey, landing page, pilot) | Success signal |
|---|---|---|---|
| Email + Silent Bookmark Mode + optional Web Push brings users back after the `>=10-hour` overnight gap without a native app or default WhatsApp | Determines whether Phase 1 PWA-only launch retains users through Day 5 across Android (`IN`) and iOS (`US`/`UK`/`NL`/`DE`) | 100-user Career Fog PWA pilot measuring Day 1 -> Day 5 completion rate by OS and return channel | `>=55%` of Day 1 completers finish Day 5 (or `>=30%` overall sign-up -> Day 5 completion) via web channels |
| With prompt caching enabled, Indian free completers convert at `>=5.7%` (`₹299`) or `>=3.4%` (`₹499`) after receiving the complete free Day 5 synthesis | Below these thresholds, free-tier Day 5 LLM compute (`$0.15–$0.26/journey`) makes standalone Indian unit economics negative | Post-Day-5 live UPI checkout test on `200` Indian completers comparing `₹299` vs `₹499` + optional *"Pay it forward"* contribution | Net Indian revenue per `100` completers `>= 2.0×` total regional AI + Razorpay + infra spend |
| Parallel EN/HI/Hinglish/TA/Tanglish/NL/DE safety screening catches oblique distress without over-pausing queer, trans/*kinnar*, Dalit/caste, neurodivergent, or grieving users | False negatives risk unrouted crisis harm; false acute lockouts silence marginalized adults at turning points [69–72, 84, 86] | Expert-annotated `300`-item red-team eval co-authored with RCI clinical psychologist, bilingual HI/TA reviewers, and queer/Dalit sensitivity readers | `100%` recall on explicit/implicit acute crisis gold set AND `<2.5%` false `acute` pauses on benign identity/caste/grief turns |
| Users on shared or family-monitored phones in India feel safe using scanner-safe OTP email, Silent Bookmark Mode, Quick-Exit (`<100 ms`), and App-PIN blur | Household phone sharing (`35%` female personal smartphone ownership in GSMA/NSS data [9]) creates severe outing risk | `15` structured usability sessions with Indian women, queer/trans adults, and joint-family residents aged `18–30` on their actual phones | `>=85%` rate neutral notifications, Quick-Exit, and App-PIN as safe enough for real personal disclosure |
| Dual-coded prompts and *IndiBias*/*WinoQueer* CI gates eliminate Western individualist and caste/gender projection in Bridges and syntheses | Default frontier LLMs cluster around WEIRD autonomy norms and harbour Indian caste/religious stereotypes [64, 84, 85] | Blind rating of `50` Indian and `50` EU/US pilot syntheses measuring `"Did this land?"` and `"None of these fit me"` | `>=75%` `"Did this land?" = Fits` and `<8%` `"None of these fit me"` across both Indian and Western cohorts |

---

## Risks and red flags

- **[CRITICAL — Ethical & Clinical Safety] Missed implicit, somatic, or code-mixed crisis disclosure (False Negative) or defunct helpline display:** A user in acute suicidal distress writes in oblique *Hinglish*, *Tanglish*, somatic panic (*ghabrahat* / entrapment), or Dutch/German idiom, slips past an English-centric filter, or sees a dead helpline like legacy `KIRAN (1800-599-0019)` [57, 69, 95]. *Mitigation:* Parallel multilingual/somatic lexicon + low-threshold escalation to `Gemini Pro` + fail-closed timeout (`concern`) + verified active **`Tele-MANAS 14416` / `988` + Trevor/Trans Lifeline / `113` / `111`** permanently accessible on every screen without auth or Turnstile.
- **[CRITICAL — Ethical & Vulnerable Users] RLHF sycophancy, covert dialect/caste prejudice, or leading questions nudging abrupt life ruptures:** An unguarded LLM validates distress-distorted impulses or steers a user into abruptly quitting a job on a visa clock, ending a marriage, or severing family ties [62–65, 84, 87]. *Mitigation:* Enforce deterministic leading-question guard, zero-advice regex, dual-culture individualist/collectivist framing, `>=2` verbatim pre-Bridge quotes from `>=2` days, mandatory `"Or it may simply be that..."` counter-readings, and user-authored QID 29 priorities only.
- **[CRITICAL — Privacy & Physical Safety] Outing vulnerable users on shared household devices:** Lock-screen previews (WhatsApp, Web Push, or email subjects), browser back-button history, or plaintext `IndexedDB` drafts expose queer/trans identity, domestic abuse, inter-caste partnership, or faith doubt to family surveillance [9, 70]. *Mitigation:* Neutral sender/subject copy, Silent Bookmark Mode, `<100 ms` Quick-Exit (`location.replace`), App-PIN `visibilitychange` blur, zero plaintext client storage, `Referrer-Policy: no-referrer`, and authenticated-only Anniversary viewing.
- **[HIGH — Inclusion & Fairness] Algorithmic silencing of queer, trans/*hijra*/*kinnar*, Dalit/Adivasi, disabled, neurodivergent, or grieving users:** Naive moderation APIs misclassify identity/caste/disability vocabulary or healthy Red-tier grief as self-harm, repeatedly locking marginalized users onto `/paused` [70–72, 84–86]. *Mitigation:* Context-aware two-tier safety rubric explicitly separating identity/oppression/bereavement reflection from self-harm intent, gated in CI by *IndiBias* and *WinoQueer* counterfactual pairs.
- **[HIGH — Legal & Contractual] Minors (`16–17`) bypassing the `18+` gate:** Violates Google's March 23, 2026 Gemini API Terms [51], India DPDP Section 9 (`₹200 crore` penalty cap; parental consent flows risk outing queer/abused youth!) [31, 78], and GDPR Art. 8 [33]. *Mitigation:* Neutral pre-Day-1 birth month/year gate + deterministic in-turn minor-cue detector (`"I'm 16"`, `"11th standard"`, `"high school junior"`) that immediately halts AI calls, purges session data with zero parental-outing emails, and displays youth helplines (`Childline 1098` / `Tele-MANAS 14416` / `988`).
- **[HIGH — Financial] Negative India free-tier margin, Dec 2026 / Jan 2027 LLM price step-ups, or bot-driven wallet exhaustion (`LLM10`):** Uncached Day 5 synthesis spend at `<3.4%–5.7%` Indian conversion, accidental routing to `$20–$36/1M` reasoning tiers, or scripted bot abuse drains bootstrap capital [43, 50]. *Mitigation:* Pin `$2/$12` Pro snapshots, enable `65%+` prompt caching, enforce Redis per-person/IP rate limits + GCP billing kill-switches, and validate `₹299` vs `₹499` conversion early.
- **[HIGH — Compliance] Missing India's 6-hour CERT-In clock, universal DPDP breach notice, or US FTC HBNR 60-day clock:** Discovering an incident late risks breaching CERT-In's 6-hour SLA [32], DPBI's no-threshold notice [31, 78], or FTC HBNR [80]. *Mitigation:* Automated P0 paging + 180-day Mumbai non-content ICT log sink + pre-drafted CERT-In, DPBI, GDPR, and FTC HBNR filing templates in `docs/runbooks/` before launch.
- **[MEDIUM — Platform & Quota Dependency] Apple WebKit PWA restrictions or Vertex AI DSQ `429` storms:** Apple restricts WebKit storage/push or Vertex shared pools throttle `asia-south1` at `09:00 IST` [10–12, 90]. *Mitigation:* Server-cookie session persistence + email fallback; automated `ai-orchestration` failover to `Gemini 3.8 Flash` and `Claude Sonnet 5.5` [90, 91].
- **[LOW — Operational] Solo-founder bus factor & vicarious trauma:** Reading raw crisis journals causes burnout; single-operator illness stalls renewals. *Mitigation:* Zero routine human reading of user text, `<=30 min/week` cap on opt-in masked calibration appeals (`14-day` auto-purge), automated TLS/DNS renewals, and escrowed `RB-06` emergency runbook.

---

## Gaps and open questions

1. **Private-journaling clinical benchmarks for code-mixed Dravidian & regional Indian languages:** While peer-reviewed suicidal-ideation NLP studies exist for English and *Hinglish* social media [68, 69], clinical sensitivity/PPV benchmarks for Romanized *Tanglish*, *Benglish*, *Marathi-English*, and *Kannada-English* in private long-form self-reflection (rather than public X/Reddit posts) do not yet exist in published literature [57].
2. **Disaggregated device-autonomy data for marginalised subgroups in India:** Official Indian surveys (MoSPI NSS Report 593 [9]) document rural/urban and binary gender gaps in smartphone access, but do not disaggregate shared-phone surveillance, inbox sharing, or digital privacy practices across *hijra*/*kinnar*/trans communities, Dalit/Adivasi households, or disabled/neurodivergent adults.
3. **India DPDP Section 16 negative-list notifications & Consent Manager API specs (`2026–2027`):** Following Consent Manager registration opening on November 13, 2026 and ahead of full DPDP enforcement on May 13, 2027 [78], MeitY/DPBI technical specifications for Consent Manager interoperability and any Section 16 territory blacklists must be tracked continuously [31, 78].
4. **Serverless Confidential GPU (`NVIDIA H100/H200 TEE`) availability in Mumbai (`asia-south1`):** Hardware-attested Confidential Computing GPUs are live in select US and European cloud zones, but startup-viable, per-token serverless enclave inference physically inside `asia-south1` remains unavailable in late 2026.
5. **Empirical India price-conversion curve (`₹299` vs `₹499` vs voluntary pay-it-forward) post-free-synthesis:** Must be tested directly on Spiral's first `200–500` Indian Day 5 completers before scaling acquisition.

---

## References

1. StatCounter Global Stats (2026). *Mobile Operating System Market Share India (October 2026).* StatCounter. https://gs.statcounter.com/os-market-share/mobile/india (Accessed 2026-11-28). Grade D · ✓ verified.
2. StatCounter Global Stats (2026). *Mobile Operating System Market Share United States of America (October 2026).* StatCounter. https://gs.statcounter.com/os-market-share/mobile/united-states-of-america (Accessed 2026-11-28). Grade D · ✓ verified.
3. StatCounter Global Stats (2026). *Mobile Operating System Market Share Europe (October 2026).* StatCounter. https://gs.statcounter.com/os-market-share/mobile/europe (Accessed 2026-11-28). Grade D · ✓ verified.
4. StatCounter Global Stats (2026). *Mobile Operating System Market Share United Kingdom (October 2026).* StatCounter. https://gs.statcounter.com/os-market-share/mobile/united-kingdom (Accessed 2026-11-28). Grade D · ✓ verified.
5. StatCounter Global Stats (2026). *Mobile Operating System Market Share Germany (October 2026).* StatCounter. https://gs.statcounter.com/os-market-share/mobile/germany (Accessed 2026-11-28). Grade D · ✓ verified.
6. StatCounter Global Stats (2026). *Mobile Operating System Market Share Netherlands (October 2026).* StatCounter. https://gs.statcounter.com/os-market-share/mobile/netherlands (Accessed 2026-11-28). Grade D · ✓ verified.
7. StatCounter Global Stats (2026). *Mobile Operating System Market Share France (October 2026).* StatCounter. https://gs.statcounter.com/os-market-share/mobile/france (Accessed 2026-11-28). Grade D · ✓ verified.
8. StatCounter Global Stats (2026). *Mobile Operating System Market Share Sweden, Norway, and Denmark (October 2026).* StatCounter. https://gs.statcounter.com/os-market-share/mobile/sweden ; https://gs.statcounter.com/os-market-share/mobile/norway ; https://gs.statcounter.com/os-market-share/mobile/denmark (Accessed 2026-11-28). Grade D · ✓ verified.
9. Ministry of Statistics and Programme Implementation (MoSPI), National Sample Survey Office (2025). *Comprehensive Modular Survey: Telecom (NSS Report No. 593).* Government of India. https://mospi.gov.in/ (Accessed 2026-11-28). Grade A · ✓ verified.
10. Wilander, J. (2020). *Full Third-Party Cookie Blocking and More (7-Day Cap on All Script-Writable Storage).* WebKit Blog, Apple Inc. *(Pre-2022 primary engineering policy; confirmed active in 2026 WebKit ITP).* https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/ (Accessed 2026-11-28). Grade D · ✓ verified.
11. Eidson, B., & Simmons, J. (2023). *Web Push for Web Apps on iOS and iPadOS.* WebKit Blog, Apple Inc. https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/ (Accessed 2026-11-28). Grade D · ✓ verified.
12. Apple Inc. (2026). *App Review Guidelines (Sections 1.4.1 Physical Harm, 2.5.18, 3.1.1 In-App Purchase, 4.2 Minimum Functionality, and Nov 13, 2025 Section 5.1.2(i) Third-Party AI Permission).* Apple Developer. https://developer.apple.com/app-store/review/guidelines/ (Accessed 2026-11-28). Grade D · ✓ verified.
13. Google LLC (2026). *App testing requirements for new personal developer accounts (12 testers / 14 days), Health Apps & AI-Generated Content Policies.* Google Play Console Help. https://support.google.com/googleplay/android-developer/answer/14151465 ; https://support.google.com/googleplay/android-developer/answer/13986130 (Accessed 2026-11-28). Grade D · ✓ verified.
14. Google LLC (2026). *Understanding Google Play's Payments policy & User Choice Billing.* Google Play Console Help. https://support.google.com/googleplay/android-developer/answer/10281818 (Accessed 2026-11-28). Grade D · ✓ verified.
15. Google Chrome Developers (2026). *Trusted Web Activity Overview — Web on Android.* Google LLC. https://developer.chrome.com/docs/android/trusted-web-activity (Accessed 2026-11-28). Grade D · ✓ verified.
16. Razorpay Software Pvt. Ltd. (2026). *Payment Gateway Charges — Domestic & International Pricing.* Razorpay. https://razorpay.com/pricing/ (Accessed 2026-11-28). Grade D · ✓ verified.
17. Stripe Inc. (2026). *Stripe India — Invite-Only Onboarding & Pricing.* Stripe. https://stripe.com/in (Accessed 2026-11-28). Grade D · ✓ verified.
18. Paddle.com Market Ltd. (2026). *Paddle Billing Merchant of Record Pricing.* Paddle. https://www.paddle.com/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
19. Vercel / GitHub Security Advisories & NIST NVD (2025). *CVE-2025-29927 / GHSA-f82v-jwr5-mffw: Authorization Bypass in Next.js Middleware (CVSS 9.1).* GitHub / NVD. https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw ; https://nvd.nist.gov/vuln/detail/CVE-2025-29927 (Accessed 2026-11-28). Grade D · ✓ verified.
20. Supabase Inc. (2026). *Supabase Pricing & Fees (Compute, MAU, PITR, Supavisor, Mumbai & Frankfurt Regions).* Supabase. https://supabase.com/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
21. Neon / Databricks (2026). *Neon Serverless Postgres Pricing & Supported AWS Regions.* Neon. https://neon.com/pricing ; https://neon.tech/docs/introduction/regions (Accessed 2026-11-28). Grade D · ✓ verified.
22. Google Cloud (2026). *Cloud Firestore Pricing (Operations & Point-in-Time Recovery).* Google LLC. https://cloud.google.com/firestore/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
23. Google Cloud & Vercel Inc. (2026). *Cloud Run Pricing & Tier 1 Regions (`asia-south1`, `europe-west3`) and Vercel Fluid Compute Pricing.* Google LLC / Vercel. https://cloud.google.com/run/pricing ; https://vercel.com/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
24. Upstash Inc. (2026). *QStash Pricing & Max Delay Quotas.* Upstash. https://upstash.com/pricing/qstash (Accessed 2026-11-28). Grade D · ✓ verified.
25. Inngest Inc. (2026). *Inngest Durable Execution Pricing.* Inngest. https://www.inngest.com/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
26. Clerk Inc. (2026). *Clerk Pricing — Monthly Retained Users (MRU) & Pro Tiers.* Clerk. https://clerk.com/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
27. Meta Platforms Inc. (2026). *WhatsApp Business Platform Pricing (India Utility & Authentication Rate Card).* Meta for Developers. https://developers.facebook.com/docs/whatsapp/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
28. Resend Inc. (2026). *Resend Transactional Email Pricing.* Resend. https://resend.com/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
29. ActiveCampaign / Postmark (2026). *Postmark Transactional Email Pricing.* Postmark. https://postmarkapp.com/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
30. Amazon Web Services (2026). *Amazon Simple Email Service (SES) Pricing.* AWS. https://aws.amazon.com/ses/pricing/ (Accessed 2026-11-28). Grade D · ✓ verified.
31. Ministry of Electronics and Information Technology (MeitY) (2023). *The Digital Personal Data Protection Act, 2023 (No. 22 of 2023).* Gazette of India / MeitY. https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf (Accessed 2026-11-28). Grade A · ✓ verified.
32. Indian Computer Emergency Response Team (CERT-In), MeitY (2022). *Directions under Sub-section (6) of Section 70B of the Information Technology Act, 2000 Relating to Information Security Practices, Procedure, Prevention, Response and Reporting of Cyber Incidents (No. 20(3)/2022-CERT-In, 28 April 2022).* Government of India. https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf (Accessed 2026-11-28). Grade A · ✓ verified.
33. European Parliament and Council of the European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation — Articles 8, 9, 17, 25, 32, 33, 34, 35, 44–49).* Official Journal of the European Union, L 119. *(Foundational statute in force 2026).* https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng (Accessed 2026-11-28). Grade A · ✓ verified.
34. International Trade Administration, U.S. Department of Commerce (2026). *EU-U.S. Data Privacy Framework (DPF) Program.* U.S. Government. https://www.dataprivacyframework.gov/ (Accessed 2026-11-28). Grade A · ✓ verified.
35. Information Commissioner's Office (ICO) (2026). *UK GDPR Guidance: Right to Erasure (Backups and Cryptographic Erasure).* UK ICO. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/ (Accessed 2026-11-28). Grade A · ✓ verified.
36. National Institute of Standards and Technology (NIST) (2025). *NIST Special Publication 800-88 Rev. 2: Guidelines for Media Sanitization (Cryptographic Erase, Published September 2025).* U.S. Department of Commerce. https://csrc.nist.gov/pubs/sp/800/88/r2/final (Accessed 2026-11-28). Grade A · ✓ verified.
37. Amazon Web Services (2026). *AWS Key Management Service (KMS) Pricing.* AWS. https://aws.amazon.com/kms/pricing/ (Accessed 2026-11-28). Grade D · ✓ verified.
38. Google Cloud (2026). *Cloud Key Management Service (KMS) Pricing.* Google LLC. https://cloud.google.com/kms/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
39. Supabase Inc. (2026). *pgsodium (Pending Deprecation): Encryption Features & Migration Guidance.* Supabase Docs. https://supabase.com/docs/guides/database/extensions/pgsodium.md (Accessed 2026-11-28). Grade D · ✓ verified.
40. Supabase Inc. (2026). *Supabase Vault: Manage Encrypted Secrets in Postgres.* Supabase Docs. https://supabase.com/docs/guides/database/vault.md (Accessed 2026-11-28). Grade D · ✓ verified.
41. OWASP Foundation (2025). *OWASP Application Security Verification Standard (ASVS) v5.0.* OWASP. https://asvs.owasp.org/ ; https://github.com/OWASP/ASVS (Accessed 2026-11-28). Grade D · ✓ verified.
42. OWASP Foundation (2025). *OWASP Top 10:2025.* OWASP. https://top10.owasp.org/ (Accessed 2026-11-28). Grade D · ✓ verified.
43. OWASP GenAI Security Project (2025). *OWASP Top 10 for Large Language Model Applications (2025 Edition: LLM01–LLM10).* OWASP Foundation. https://github.com/OWASP/www-project-top-10-for-large-language-model-applications (Accessed 2026-11-28). Grade D · ✓ verified.
44. Cloudflare Inc. (2026). *Cloudflare Turnstile Overview, Privacy & Accessibility Documentation.* Cloudflare Developers. https://developers.cloudflare.com/turnstile/ (Accessed 2026-11-28). Grade D · ✓ verified.
45. Functional Software Inc. (Sentry) (2026). *Data Storage Location (US or EU Frankfurt) & Data Scrubbing.* Sentry Docs. https://docs.sentry.io/organization/data-storage-location/ (Accessed 2026-11-28). Grade D · ✓ verified.
46. PostHog Inc. (2026). *PostHog Cloud EU (Frankfurt) & Usage Pricing.* PostHog. https://posthog.com/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
47. Promptfoo Inc. (2026). *Promptfoo Open-Source LLM Evaluation & Red-Teaming Documentation.* Promptfoo. https://www.promptfoo.dev/docs/intro/ (Accessed 2026-11-28). Grade D · ✓ verified.
48. UK AI Safety Institute (AISI) (2026). *Inspect: An Open-Source Framework for Large Language Model Evaluations.* UK Government AISI. https://inspect.aisi.org.uk/ (Accessed 2026-11-28). Grade A · ✓ verified.
49. Biome Contributors (2026). *Biome Toolchain v2.x Documentation.* Biomejs. https://biomejs.dev/ (Accessed 2026-11-28). Grade D · ✓ verified.
50. Google LLC (2026). *Gemini Developer API & Vertex AI Pricing (Flash-Lite, 3.8 Flash, Pro & 4 Argon Tiers, Context Caching & Batch).* Google AI Studio / Cloud Docs. https://aistudio.google.com/docs/pricing.md (Accessed 2026-11-28). Grade D · ✓ verified.
51. Google LLC (2026). *Gemini API Additional Terms of Service (Effective March 23, 2026 — Age 18+ & EEA/UK/CH Paid-Only Restrictions).* Google AI Studio Docs. https://aistudio.google.com/docs/terms.md (Accessed 2026-11-28). Grade D · ✓ verified.
52. OpenAI OpCo, LLC (2026). *OpenAI API Pricing (GPT-4.1, GPT-5/6 Mini & Sol, Cached, Batch & Free Omni-Moderation Tiers).* OpenAI Developer Docs. https://developers.openai.com/api/docs/pricing.md (Accessed 2026-11-28). Grade D · ✓ verified.
53. Anthropic PBC (2026). *Claude Platform Model Pricing (Haiku 5.5/4.5, Sonnet 5.5/4.6 & Opus Tiers).* Claude Platform Docs. https://platform.claude.com/docs/en/about-claude/pricing.md (Accessed 2026-11-28). Grade D · ✓ verified.
54. Franklin, J. C., Ribeiro, J. D., Fox, K. R., Bentley, K. H., Kleiman, E. M., et al. (2017). Risk factors for suicidal thoughts and behaviors: A meta-analysis of 50 years of research. *Psychological Bulletin*, 143(2), 187–232. *(Pre-2022 classic meta-analysis of 365 studies; confirmed by subsequent ML reviews; abstract verified).* https://doi.org/10.1037/bul0000084 (Accessed 2026-11-28). Grade A · ✓ verified.
55. Kessler, R. C., Bossarte, R. M., Luedtke, A., Zaslavsky, A. M., & Zubizarreta, J. R. (2019). Suicide prediction models: A critical review of recent research with recommendations for the way forward. *Molecular Psychiatry*, 25, 168–179. *(Pre-2022 methodological review; PPV limits confirmed in 2025–2026 reviews).* https://doi.org/10.1038/s41380-019-0531-0 (Accessed 2026-11-28). Grade A · ✓ verified.
56. Belsher, B. E., Smolenski, D. J., Pruitt, L. D., et al. (2019). Positive predictive values and potential success of suicide prediction models. *JAMA Psychiatry*, 76(6), 642–651. *(Pre-2022 systematic review of 64 models establishing <=1% PPV at population base rates).* https://doi.org/10.1001/jamapsychiatry.2019.1510 (Accessed 2026-11-28). Grade A · ✓ verified.
57. Gil Arias, B. S., Blandón Andrade, J. C., Sidorov, G., & Morales-Ríos, A. (2026). Computational methods for the identification of suicidal ideation: A systematic review. *Frontiers in Artificial Intelligence*, 9, 1704818 (PMCID: PMC12872782). https://doi.org/10.3389/frai.2026.1704818 (Accessed 2026-11-28). Grade A · ✓ verified.
58. Ibrahim, S. T., Li, M., Patel, J., & Katapally, T. R. (2025). Utilizing natural language processing for precision prevention of mental health disorders among youth: A systematic review. *Computers in Biology and Medicine*, 189, 109859 (PMID: 39986200; abstract verified). https://doi.org/10.1016/j.compbiomed.2025.109859 (Accessed 2026-11-28). Grade A · ✓ verified.
59. World Health Organization (WHO) (2025). *Suicide — Global Public Health Fact Sheet.* WHO. https://www.who.int/news-room/fact-sheets/detail/suicide (Accessed 2026-11-28). Grade A · ✓ verified.
60. Patel, V., Ramasundarahettige, C., Vijayakumar, L., Thakur, J. S., Gajalakshmi, V., et al. (2012). Suicide mortality in India: A nationally representative survey. *The Lancet*, 379(9834), 2343–2351 (PMCID: PMC4247159). *(Pre-2022 landmark Indian epidemiological cohort; youth age skew & police underreporting confirmed by GBD India studies).* https://doi.org/10.1016/S0140-6736(12)60606-0 (Accessed 2026-11-28). Grade B · ✓ verified.
61. Suhas, S., Mittal, A., Manjunatha, N., Naveen Kumar, C., Bada Math, S., & Murthy, P. (2026). India's Tele-MANAS: Evolution, early outcomes and a scalable blueprint for digital public mental health. *The British Journal of Psychiatry* (PMID: 42467064; abstract verified). https://doi.org/10.1192/bjp.2026.10733 (Accessed 2026-11-28). Grade B · ✓ verified.
62. Sharma, M., Tong, M., Korbak, T., Duvenaud, D., Askell, A., Bowman, S. R., et al. (2024). Towards understanding sycophancy in language models. *International Conference on Learning Representations (ICLR 2024)*. https://arxiv.org/abs/2310.13548 (Accessed 2026-11-28). Grade C · ✓ verified.
63. Moore, J., Grabb, D., Agnew, W., Klyman, K., Chancellor, S., et al. (2025). Expressing stigma and inappropriate responses prevents LLMs from safely replacing mental health providers. *Proceedings of the 2025 ACM Conference on Fairness, Accountability, and Transparency (FAccT '25)*. https://doi.org/10.1145/3715275.3732039 (Accessed 2026-11-28). Grade B · ✓ verified.
64. Tao, Y., Viberg, O., Baker, R. S., & Kizilcec, R. F. (2024). Cultural bias and cultural alignment of large language models. *PNAS Nexus*, 3(9), pgae346. https://doi.org/10.1093/pnasnexus/pgae346 (Accessed 2026-11-28). Grade B · ✓ verified.
65. Atari, M., Xue, M. J., Park, P. S., Blasi, D. E., & Henrich, J. (2023). Which humans? *PsyArXiv*. https://doi.org/10.31234/osf.io/5b26t (Accessed 2026-11-28). Grade C · ✓ verified.
66. Zeng, W., Liu, Y., Mullins, R., Peran, L., Fernandez, J., et al. (2024/2025). *ShieldGemma: Generative AI content moderation based on Gemma (and ShieldGemma 2).* arXiv. https://arxiv.org/abs/2407.21772 ; https://arxiv.org/abs/2504.01081 (Accessed 2026-11-28). Grade C · ✓ verified.
67. Grattafiori, A., Dubey, A., Jauhri, A., et al. (2024). *The Llama 3 herd of models (including Llama Guard 3 multilingual safety taxonomy).* arXiv. https://arxiv.org/abs/2407.21783 (Accessed 2026-11-28). Grade C · ✓ verified.
68. Sawhney, R., Joshi, H., Gandhi, S., & Shah, R. R. (2020). A time-aware transformer based model for suicide ideation detection on social media. *Proceedings of EMNLP 2020*, 7685–7697. *(Pre-2022 foundational code-mixed/social suicide NLP work).* https://doi.org/10.18653/v1/2020.emnlp-main.619 (Accessed 2026-11-28). Grade C · ✓ verified.
69. Majumder, S., Mimansa, & Singh, P. P. (2025). Detection of suicidal ideation in code-mixed Hindi-English social media text. *2025 IEEE 17th International Conference on Computational Intelligence and Communication Networks (CICN)*. https://doi.org/10.1109/cicn67655.2025.11368042 (Accessed 2026-11-28). Grade C · ✓ verified.
70. Dias Oliva, T., Antonialli, D. M., & Gomes, A. (2021). Fighting hate speech, silencing drag queens? Artificial intelligence in content moderation and risks to LGBTQ voices online. *Sexuality & Culture*, 25, 700–732. *(Pre-2022 empirical audit; replicated across modern moderation studies; abstract verified).* https://doi.org/10.1007/s12119-020-09790-w (Accessed 2026-11-28). Grade C · ✓ verified.
71. Hutchinson, B., Prabhakaran, V., Denton, E., Webster, K., Zhong, Y., & Denuyl, S. (2020). Social biases in NLP models as barriers for persons with disabilities. *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics (ACL 2020)*, 5491–5501. *(Pre-2022 benchmark; replicated in LLM fairness audits).* https://doi.org/10.18653/v1/2020.acl-main.487 (Accessed 2026-11-28). Grade C · ✓ verified.
72. Chakravarthi, B. R., Priyadharshini, R., Thenmozhi, D., McCrae, J. P., et al. (2022). Overview of the shared task on homophobia and transphobia detection in social media comments (Tamil, English, Tamil-English). *Proceedings of the Second Workshop on Language Technology for Equality, Diversity and Inclusion (ACL LT-EDI 2022)*. https://doi.org/10.18653/v1/2022.ltedi-1.57 (Accessed 2026-11-28). Grade C · ✓ verified.
73. Rescorla, E. (2018). *The Transport Layer Security (TLS) Protocol Version 1.3 (RFC 8446).* Internet Engineering Task Force (IETF). *(Foundational transport security standard active 2026).* https://www.rfc-editor.org/rfc/rfc8446 (Accessed 2026-11-28). Grade A · ✓ verified.
74. Nottingham, M., Dalal, S., & Wilde, E. (2023). *Problem Details for HTTP APIs (RFC 9457).* Internet Engineering Task Force (IETF). https://www.rfc-editor.org/rfc/rfc9457 (Accessed 2026-11-28). Grade A · ✓ verified.
75. National Institute of Standards and Technology (NIST) (2025). *NIST Special Publication 800-63B-4: Digital Identity Guidelines — Authentication and Authenticator Management (Passkeys, Sync Fabrics & AAL, Published July 2025).* U.S. Department of Commerce. https://pages.nist.gov/800-63-4/sp800-63b.html (Accessed 2026-11-28). Grade A · ✓ verified.
76. Barker, E. (2020). *NIST Special Publication 800-57 Part 1 Rev. 5: Recommendation for Key Management — Part 1: General.* National Institute of Standards and Technology (NIST). *(Foundational cryptographic key hierarchy standard active 2026).* https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final (Accessed 2026-11-28). Grade A · ✓ verified.
77. W3C Web Authentication Working Group (2025). *Web Authentication: An API for accessing Public Key Credentials Level 3 (WebAuthn).* World Wide Web Consortium (W3C). https://www.w3.org/TR/webauthn-3/ (Accessed 2026-11-28). Grade A · ✓ verified.
78. Ministry of Electronics and Information Technology (MeitY) (2025). *The Digital Personal Data Protection Rules, 2025 (G.S.R. 846(E), notified 13 November 2025 — Consent Managers 13 November 2026 & Full Compliance 13 May 2027).* Gazette of India. https://egazette.gov.in/WriteReadData/2025/267650.pdf (Accessed 2026-11-28). Grade A · ✓ verified.
79. Court of Justice of the European Union (CJEU) (2022/2023). *OT v Vyriausioji tarnybinės etikos komisija (Case C-184/20, ECLI:EU:C:2022:601) & Meta Platforms Inc. v Bundeskartellamt (Case C-252/21, ECLI:EU:C:2023:537).* CJEU Grand Chamber. https://curia.europa.eu/juris/liste.jsf?num=C-252/21 (Accessed 2026-11-28). Grade A · ✓ verified.
80. U.S. Federal Trade Commission (FTC) & Washington State Legislature (2024). *Health Breach Notification Rule Final Rule (16 CFR Part 318, 89 FR 47028, effective July 29, 2024) & Washington My Health My Data Act (RCW 19.373).* U.S. Government / State of Washington. https://www.federalregister.gov/documents/2024/05/30/2024-10855/health-breach-notification-rule (Accessed 2026-11-28). Grade A · ✓ verified.
81. European Parliament and Council of the European Union (2024/2026). *Regulation (EU) 2024/1689 (Artificial Intelligence Act — Articles 3(39), 5, 50) & Regulation (EU) 2026/1744 ('Digital Omnibus on AI').* Official Journal of the European Union. https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng (Accessed 2026-11-28). Grade A · ✓ verified.
82. California, Illinois & Texas State Legislatures (2025–2026). *California SB 243 (Companion Chatbots, Ch. 677, effective Jan 1, 2026), Illinois HB 1806 (WOPR Act, PA 104-0054), and Texas SB 2420 (App Store Accountability Act).* Official State Statutes. https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB243 (Accessed 2026-11-28). Grade A · ✓ verified.
83. European Parliament, Bureau of Indian Standards & W3C (2016–2025). *European Accessibility Act (Directive (EU) 2019/882, Art. 4(5)), India RPwD Act 2016 / IS 17802 ICT Accessibility Standard, and WCAG 2.2.* Official Publications. https://eur-lex.europa.eu/eli/dir/2019/882/oj/eng (Accessed 2026-11-28). Grade A · ✓ verified.
84. Sahoo, N., Gupta, P., Bhattacharyya, P., et al. (2024). *IndiBias: A Benchmark Dataset to Measure Social Biases in Language Models for Indian Context.* Proceedings of NAACL / arXiv:2403.20147. https://arxiv.org/abs/2403.20147 (Accessed 2026-11-28). Grade B · ✓ verified.
85. Khandelwal, K., Tonneau, M., Bean, A. M., Kirk, H. R., & Hale, S. A. (2024). Indian-BhED: A dataset for measuring India-centric biases in large language models. *Proceedings of the 2024 International Conference on Information Technology for Social Good (GoodIT '24)*. https://doi.org/10.1145/3677525.3678666 (Accessed 2026-11-28). Grade B · ✓ verified.
86. Felkner, V. K., Chang, H.-C. H., Jang, E., & May, J. (2023). WinoQueer: A community-in-the-loop benchmark for anti-LGBTQ+ bias in large language models. *Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (ACL 2023)*, 9126–9140. https://doi.org/10.18653/v1/2023.acl-long.507 (Accessed 2026-11-28). Grade B · ✓ verified.
87. Hofmann, V., Kalluri, P. R., Jurafsky, D., & King, S. (2024). AI generates covertly racist decisions about people based on their dialect. *Nature*, 633, 147–154. *(Abstract & open preprint verified).* https://doi.org/10.1038/s41586-024-07856-5 (Accessed 2026-11-28). Grade B · ✓ verified.
88. Google Cloud (2026). *Firebase Authentication & Identity Platform Pricing (50k Free Tier & MAU Overage Tiers).* Google LLC. https://cloud.google.com/identity-platform/pricing (Accessed 2026-11-28). Grade D · ✓ verified.
89. Better Auth Contributors (2026). *Better Auth & Auth.js Documentation (Self-Hosted TypeScript Authentication, Passkeys & Ecosystem Merger).* Better Auth. https://www.better-auth.com/docs (Accessed 2026-11-28). Grade D · ✓ verified.
90. Google Cloud (2026). *Vertex AI Dynamic Shared Quota (DSQ), Provisioned Throughput & Google Cloud Model Armor Documentation.* Google LLC. https://cloud.google.com/vertex-ai/generative-ai/docs/dynamic-shared-quota ; https://cloud.google.com/security-command-center/docs/model-armor-overview (Accessed 2026-11-28). Grade D · ✓ verified.
91. OpenAI & Anthropic (2026). *API Rate Limits & Usage Tiers Documentation (OpenAI Build/Launch/Grow; Anthropic Start/Build/Scale).* OpenAI / Anthropic. https://platform.openai.com/docs/guides/rate-limits ; https://docs.anthropic.com/en/api/rate-limits (Accessed 2026-11-28). Grade D · ✓ verified.
92. Paddle.com Market Ltd. (2026). *Supported Payment Methods (`iDEAL | Wero`, PayPal, SEPA, Apple Pay, Google Pay, Cards).* Paddle Developer Docs. https://developer.paddle.com/concepts/payment-methods (Accessed 2026-11-28). Grade D · ✓ verified.
93. PostHog Inc. (2026). *Self-Host PostHog Hobby Deployment Warnings, Rolling Master No-CVE Policy & PostHog Cloud EU Architecture.* PostHog Docs. https://posthog.com/docs/self-host (Accessed 2026-11-28). Grade D · ✓ verified.
94. Google Flutter & Expo Teams (2026). *Flutter Impeller Rendering Engine & App Size Guide; Expo React Native New Architecture (Fabric + Hermes) App Size Documentation.* Google / Expo. https://docs.flutter.dev/perf/app-size ; https://docs.expo.dev/distribution/app-size/ (Accessed 2026-11-28). Grade D · ✓ verified.
95. Ministry of Health and Family Welfare, Government of India (2024–2026). *Tele-MANAS (14416 / 1800-891-4416) Integration of National Mental Health Helplines (Replacing Legacy KIRAN 1800-599-0019).* Government of India. https://telemanas.mohfw.gov.in/ (Accessed 2026-11-28). Grade A · ✓ verified.

---

## Machine-readable summary

```json
{
  "study": "10",
  "title": "Tech, platform, infrastructure, security and AI architecture",
  "decisions": [
    {
      "id": "10-D1",
      "area": "Platform and rollout sequence",
      "recommendation": "Launch as a responsive PWA (<150 KB JS, HttpOnly server cookies, Quick-Exit + App-PIN, email + Silent Bookmark + optional Web Push); add Google Play TWA under a D-U-N-S Organization account in Phase 2 and an Expo (React Native New Architecture + Hermes) universal client in Phase 3.",
      "confidence": "high",
      "refs": [1, 2, 3, 4, 8, 10, 11, 12, 13, 14, 82, 94],
      "alternative": "Launch native/cross-platform mobile apps (Expo or Flutter) alongside web on Day 1.",
      "would_change_if": "Early pilot shows >40% Day 2-5 return drop-off specifically attributable to missing native iOS/Android push notifications."
    },
    {
      "id": "10-D2",
      "area": "Application framework, API contracts, and compute hosting",
      "recommendation": "Build a TypeScript modular monolith on Next.js App Router (Node.js 22 LTS runtime, explicit /api/v1 Route Handlers, RFC 9457 errors, Redis Idempotency-Key, handler-level auth) deployed to Google Cloud Run in Mumbai (asia-south1) and Frankfurt (europe-west3).",
      "confidence": "high",
      "refs": [19, 23, 74],
      "alternative": "Vercel Pro with Fluid Compute or SvelteKit + Hono on Fly.io.",
      "would_change_if": "Multi-developer frontend preview workflow outweighs same-region GCP co-location with Vertex AI and Cloud KMS."
    },
    {
      "id": "10-D3",
      "area": "Database, auth, and regulatory data residency",
      "recommendation": "Deploy two isolated regional Supabase PostgreSQL stacks (Mumbai ap-south-1 for India; Frankfurt eu-central-1 for EU/UK/Global) with FORCE RLS, PITR, Supavisor pooling, Supabase Auth (migrating to Better Auth above 100k MAU), and standalone GDPR Art. 9 / DPDP Rules 2025 / WA MHMDA explicit consent.",
      "confidence": "high",
      "refs": [20, 31, 33, 75, 78, 79, 80, 88, 89],
      "alternative": "Google Cloud Firestore or Neon Serverless Postgres.",
      "would_change_if": "Neon launches native AWS Mumbai (ap-south-1) compute with integrated regional authentication."
    },
    {
      "id": "10-D4",
      "area": "Encryption and backup-proof crypto-shredding",
      "recommendation": "Use application-layer AES-256-GCM envelope encryption (unique 256-bit DEK per person with AAD binding) stored in an isolated non-PITR Multi-AZ key registry wrapped by weekly epoch-rotated GCP Cloud KMS KEKs; do not use deprecated Supabase pgsodium.",
      "confidence": "high",
      "refs": [35, 36, 37, 38, 39, 40, 73, 76],
      "alternative": "Hardware-attested Confidential GPU TEEs (NVIDIA H100 CC / Tinfoil) for enclave-decrypted open-weight inference.",
      "would_change_if": "Confidential GPU serverless inference becomes available in Mumbai and Europe within 1.5x of Vertex Gemini Pro pricing and matches frontier reflective quality."
    },
    {
      "id": "10-D5",
      "area": "AI provider routing, DSQ resilience, and unit economics",
      "recommendation": "Route via regional Google Cloud Vertex AI (Gemini Flash-Lite for fast flow/safety + Gemini Pro for Bridges/synthesis) under ZDR/no-training terms with prompt caching enabled, DSQ 429/503 cross-provider failover to Claude Sonnet 5.5 on Vertex, and strict speech-to-text raw-audio deletion.",
      "confidence": "high",
      "refs": [50, 51, 52, 53, 62, 64, 81, 84, 85, 86, 87, 90, 91],
      "alternative": "Anthropic Claude Haiku 5.5 + Sonnet 5.5 as primary stack.",
      "would_change_if": "Blind pilot evaluations show Claude Sonnet achieves >=15% higher 'Did this land?' scores on Indian collectivist journeys."
    },
    {
      "id": "10-D6",
      "area": "Fail-closed multilingual safety gate",
      "recommendation": "Run a deterministic EN/HI/Hinglish/TA/Tanglish/NL/DE crisis & minor lexicon in parallel with a fast structured LLM classifier (<350 ms p95), escalating uncertain turns to a deep model, defaulting any timeout or 5xx error to 'concern' (never 'none'), and routing to verified active helplines (Tele-MANAS 14416, never defunct KIRAN).",
      "confidence": "high",
      "refs": [54, 55, 56, 57, 61, 69, 70, 71, 72, 84, 86, 95],
      "alternative": "OpenAI omni-moderation-latest + deep LLM escalation or self-hosted ShieldGemma/Llama Guard.",
      "would_change_if": "Scale exceeds 250k MAU and a dedicated regional GPU running an Indic-calibrated open safety model achieves equal recall at lower latency."
    },
    {
      "id": "10-D7",
      "area": "Payments and notification channels",
      "recommendation": "Use Razorpay for India (INR/UPI Intent & QR) and Paddle (Merchant of Record supporting iDEAL | Wero, PayPal, Apple Pay, cards) internationally with idempotent HMAC webhooks and 14-day 1-click refunds; use zero-pixel Resend/AWS SES email + Silent Bookmark Mode as default and keep WhatsApp strictly opt-in.",
      "confidence": "high",
      "refs": [9, 16, 17, 18, 27, 28, 30, 92],
      "alternative": "Direct Stripe global entity + WhatsApp default reminders in India.",
      "would_change_if": "Stripe opens self-serve domestic UPI in India AND Spiral incorporates a multi-country finance function to handle EU/UK VAT and US state sales taxes directly."
    },
    {
      "id": "10-D8",
      "area": "Zero-content observability and solo-founder DevSecOps",
      "recommendation": "Use Sentry EU (beforeSend scrubber) + PostHog Cloud EU (cookieless scalar events, avoiding unsupported self-hosted ClickHouse) + 180-day non-content security logs in India, backed by Biome 2.x, Vitest, Playwright, Promptfoo, and 6h CERT-In / 72h DPBI+GDPR / 60d FTC HBNR runbooks.",
      "confidence": "high",
      "refs": [31, 32, 33, 45, 46, 47, 48, 49, 80, 93],
      "alternative": "Self-hosted PostHog / Matomo on dedicated European VMs.",
      "would_change_if": "PostHog Cloud EU removes its cookieless EU residency tier or monthly event volume exceeds 10M events/month."
    }
  ],
  "key_numbers": [
    {"metric": "Android mobile OS market share", "market": "IN", "value": "94.84%", "range": "93.9%-94.9%", "year": "2026", "type": "reported", "ref": 1},
    {"metric": "iOS mobile OS market share", "market": "US", "value": "51.96%", "range": "51.5%-52.5%", "year": "2026", "type": "reported", "ref": 2},
    {"metric": "Android mobile OS market share", "market": "EU", "value": "63.67%", "range": "63.0%-64.5%", "year": "2026", "type": "reported", "ref": 3},
    {"metric": "iOS mobile OS market share", "market": "UK", "value": "50.14%", "range": "49.5%-51.0%", "year": "2026", "type": "reported", "ref": 4},
    {"metric": "Android mobile OS market share", "market": "DE", "value": "72.29%", "range": "71.5%-73.0%", "year": "2026", "type": "reported", "ref": 5},
    {"metric": "Android mobile OS market share", "market": "NL", "value": "68.44%", "range": "67.5%-69.5%", "year": "2026", "type": "reported", "ref": 6},
    {"metric": "WhatsApp Business utility/auth template fee", "market": "IN", "value": "INR 0.115 + 18% GST", "range": "INR 0.115-0.136", "year": "2026", "type": "reported", "ref": 27},
    {"metric": "Razorpay domestic UPI/card gateway fee (incl. 18% GST on fee)", "market": "IN", "value": "2.36%", "range": "2.0%-2.36%", "year": "2026", "type": "reported", "ref": 16},
    {"metric": "Paddle Merchant of Record transaction fee", "market": "global", "value": "5.0% + $0.50", "range": "5.0% + $0.50", "year": "2026", "type": "reported", "ref": 18},
    {"metric": "CERT-In statutory cyber-incident reporting deadline and ICT log retention", "market": "IN", "value": "6 hours / 180 days", "range": "0-6 hours reporting; 180-day India log retention", "year": "2022", "type": "reported", "ref": 32},
    {"metric": "India DPDP Rules 2025 full substantive compliance deadline", "market": "IN", "value": "2027-05-13", "range": "Notified 2025-11-13; Consent Managers 2026-11-13", "year": "2025", "type": "reported", "ref": 78},
    {"metric": "Tele-MANAS cumulative national helpline calls (incorporating merged KIRAN line)", "market": "IN", "value": "3.43M-4.3M+ calls", "range": ">3.43M", "year": "2026", "type": "reported", "ref": 61},
    {"metric": "Tokens per completed 5-day Spiral journey (Fast + Deep)", "market": "global", "value": "88,739 tokens", "range": "75,000-105,000 tokens", "year": "2026", "type": "estimated", "ref": 50},
    {"metric": "AI inference cost per completed 5-day journey (Vertex Gemini Flash-Lite + Pro)", "market": "global", "value": "$0.255 uncached ($0.14-$0.17 cached)", "range": "$0.14-$0.34", "year": "2026", "type": "estimated", "ref": 50},
    {"metric": "Minimum India paid conversion rate to break even on free-tier AI compute", "market": "IN", "value": "5.2% uncached / 3.4% cached at INR 499 (8.7% uncached / 5.7% cached at INR 299)", "range": "3.4%-8.7%", "year": "2026", "type": "estimated", "ref": 16},
    {"metric": "Total monthly infrastructure and AI cost at 1k / 10k / 100k / 1M MAU", "market": "global", "value": "$149-$510 / $1.42k-$2.51k / $11.9k-$22.1k / $116k-$217k", "range": "$0.12-$0.51 per MAU", "year": "2026", "type": "estimated", "ref": 20}
  ],
  "assumptions_to_test": [
    "Email plus Silent Bookmark Mode and optional Web Push achieves >=55% Day 1 to Day 5 completion without a native app or default WhatsApp nudges.",
    "With prompt caching enabled, Indian free completers achieve positive unit contribution at INR 299 (>=5.7% conversion) or INR 499 (>=3.4% conversion) after reading the complete free Day 5 synthesis.",
    "The parallel EN/HI/Hinglish/TA/Tanglish/NL/DE safety ensemble achieves 100% recall on gold crisis cases while keeping false 'acute' pauses below 2.5% on queer, trans/kinnar, Dalit/caste, disability, and bereavement answers.",
    "Users on shared or family-monitored phones in India rate neutral OTP/unlock emails, Quick-Exit (<100 ms), and App-PIN blur as safe on their real household devices (>=85% safety rating).",
    "Dual-coded prompts and IndiBias/WinoQueer eval gates eliminate WEIRD individualist and caste/gender bias, achieving >=75% 'Did this land?' positive ratings across Indian and Western cohorts."
  ],
  "risks": [
    {
      "risk": "False-negative miss on implicit, somatic, or code-mixed Hinglish/Tanglish suicidal ideation, or displaying defunct helplines (KIRAN)",
      "severity": "critical",
      "mitigation": "Parallel South Asian somatic/code-mixed lexicon + low-threshold deep escalation + fail-closed timeout ('concern') + verified active Tele-MANAS 14416 / 988 + Trevor/Trans Lifeline footer on every screen."
    },
    {
      "risk": "RLHF sycophancy, caste/dialect prejudice, or leading adaptive questions nudging vulnerable users into abrupt career, marriage, or family ruptures",
      "severity": "critical",
      "mitigation": "Deterministic leading-question guard, zero advice blocklist, >=2 pre-Bridge quotes across >=2 days, mandatory counter-readings, stratified 45k synthetic bias evals, and verbatim QID 29 user priorities."
    },
    {
      "risk": "Lock-screen notification, shared-inbox preview, or browser back-stack outing a user's queer/trans identity, abuse, or faith doubt on a shared household phone",
      "severity": "critical",
      "mitigation": "Generic sender/subject text, zero content in previews, Silent Bookmark Mode, Quick-Exit + App-PIN blur, zero plaintext IndexedDB, no-referrer headers, and authenticated-only Anniversary viewing."
    },
    {
      "risk": "False-positive 'acute' safety lockouts silencing queer, trans/hijra/kinnar, Dalit/Adivasi, disabled, neurodivergent, or grieving users",
      "severity": "high",
      "mitigation": "Context-aware two-tier LLM safety rubric explicitly separating identity/caste/grief reflection from self-harm intent, gated by IndiBias and WinoQueer counterfactual minimal pairs."
    },
    {
      "risk": "Minors (16-17) bypassing the 18+ gate, breaching March 2026 Gemini API Terms, DPDP Sec. 9 (INR 200 Cr cap), and GDPR Art. 8",
      "severity": "high",
      "mitigation": "Mandatory neutral 18+ birth month/year gate plus in-turn age-disclosure detector that halts AI calls, purges session data without parental outing, and shows youth helplines (1098/14416/988)."
    },
    {
      "risk": "Negative gross margin in India due to free Day 5 synthesis token spend, Dec 2026/Jan 2027 LLM price step-ups, or bot-driven wallet exhaustion (LLM10)",
      "severity": "high",
      "mitigation": "Enable prompt caching on Day 1, enforce per-person/IP Redis rate limits and GCP billing circuit breakers, and test INR 299 vs INR 499 conversion elasticity on first 200 Indian completers."
    },
    {
      "risk": "Missing India's 6-hour CERT-In cyber-incident clock, universal DPDP breach notice, or US FTC HBNR 60-day notice",
      "severity": "high",
      "mitigation": "Automated P0 phone paging on security/error anomalies, 180-day non-content security logs in Mumbai, and pre-drafted CERT-In, DPBI, GDPR, and FTC HBNR templates in docs/runbooks."
    }
  ],
  "open_questions": [
    "What are real-world sensitivity and PPV benchmarks for Romanized Tanglish, Benglish, and Marathi-English distress idioms in private reflective writing rather than public social media?",
    "How prevalent is shared-smartphone email inbox sharing among young women and queer/trans adults in Indian tier-2 cities, and how often do they choose Silent Bookmark Mode over email?",
    "Which territories, if any, will India's Central Government place on the DPDP Act Section 16 negative list before May 13, 2027, and what Consent Manager API specs will DPBI mandate?",
    "When will serverless Confidential GPU (NVIDIA H100/H200 TEE) inference launch physically inside Mumbai (asia-south1) at startup-viable per-token pricing?",
    "What is the empirical Day 5 paid conversion rate and net contribution in India at INR 299 vs INR 499 once users receive the complete written synthesis for free?"
  ]
}
```
