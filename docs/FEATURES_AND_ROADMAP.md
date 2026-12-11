# Features & Product Roadmap — All-India News Management Platform

[Back to Showcase Overview](../README.md) · [Architecture & Database Plan](ARCHITECTURE_AND_DATABASE.md) · [Design System & UX](DESIGN_AND_UX.md)

**Do Record** (`dorecord.in`) is engineered as an **All-India Digital News Management Platform & Newsroom CRM**, uniting public broadsheet publishing, a no-code Visual Website Studio, multimedia storytelling, and newsroom recruitment in one platform.

---

## 1. Implemented Features (Verified in Production Codebase)

### Public Reader Experience
- **Layout-Driven Broadsheet (`/`):** Hero Lead Bento, Desk Dispatches, Curved-Mask Inertial Visual Carousel (supporting images and muted looping clips), Trending `#01–#10`, regional/district hubs, Web Stories strip, Video Reports, and Instagram Reels.
- **Article Reader (`/news/:slug`, `/article/:slug`):** Canonical article routes with 5-star reader ratings, cloud-synced bookmarks, reading progress hairline, reader typography controls (font size, line spacing, reading surface tint), and bilingual Hindi/English Web Speech API audio narration (TTS).
- **Weather & AQI Widget:** Live weather, humidity, wind, AQI classification, and 3-day forecast via `/api/weather` with city switching and offline fallback.
- **Discovery & Syndication:** Instant search (`/search`), IST date archive (`/archive`), RSS feed (`/rss.xml`), and XML sitemap (`/sitemap.xml`).
- **PWA Offline Support:** Installable web app with Workbox caching (`NetworkFirst` for news APIs, `StaleWhileRevalidate` for media, `CacheFirst` for fonts) and offline fallback.

### Newsroom CMS & CRM
- **6-Workspace Editorial Shell:** Overview, Newsroom, Media & Ticker, Job Applications, Website Editor, and Settings & Team.
- **Editorial Lifecycle:** `DRAFT` → `PENDING_REVIEW` → `CHANGES_REQUESTED` / `SCHEDULED` / `PUBLISHED` → `ARCHIVED` with revision history and HI↔EN translation assistance.
- **Visual Website Studio:** Desktop & Mobile live preview canvas, clickable section & story-seat inspector, preset templates, draft autosave, and publish/revert controls.
- **Recruitment & Audience CRM:** End-to-end Job Application & Journalist promotion desk (`/apply-job` → `/applicant` → 1-click promotion) plus Subscribers & Signups inbox with optional Resend email alerts.

---

## 2. Partially Implemented Features

- **PostgreSQL + S3 Persistence (`InsForge`):** Relational SQL schema (`server/schema.sql`) and async write-mirroring exist, while runtime reads still use the local atomic JSON store.
- **AI News Assistant:** The toggleable chat widget (`enableAiChatbot`, default `false`) is wired to deterministic keyword search rather than a live LLM.

---

## 3. Planned Roadmap (All-India Scale)

| Priority | Initiative | Target Outcome |
| :---: | :--- | :--- |
| **P0** | Dynamic SSR Open Graph Meta Injection | Per-article crawler `<meta>` tags for WhatsApp, Facebook, and Google |
| **P0** | Security Headers & Seed Hygiene | Production CSP/HSTS headers and `NODE_ENV`-gated starter accounts |
| **P1** | Full PostgreSQL Read/Write Cutover | Indexed cursor pagination & `pg_trgm` bilingual search for 100,000+ records/year |
| **P1** | Object Storage & Image Variant Pipeline | Pre-generated WebP `thumb` / `card` / `hero` variants on S3 / Cloudflare R2 |
| **P2** | Modular Express Routers & Code Splitting | Domain-split backend routers and lazy-loaded admin studio bundles |
| **P2** | Digital E-Paper Viewer & `news-sitemap.xml` | Multi-edition e-paper reader and 48-hour Google News XML feed |
