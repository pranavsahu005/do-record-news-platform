# Features & Product Roadmap — All-India News Management Platform

**Do Record** (`dorecord.in`) is engineered as an **All-India Digital News Management Platform & Newsroom CRM**, supporting national desks, state/district bureaus, and bilingual (English & Hindi Devanagari) publishing from a single unified control plane.

---

## Implemented Capabilities (Live)

### 1. Public News Platform
- **Layout-Driven Broadsheet:** Hero Lead Bento, Desk Dispatches, Curved-Mask Visual Carousel (images + muted looping clips), Trending `#01–#10`, Regional/District Feeds, Web Stories strip, Video Reports, and Instagram Reels.
- **Article Reader:** Canonical `/news/:slug` and `/article/:slug` routes, 5-star reader ratings, cloud-synced bookmarks, reading progress bar, reader typography controls, and bilingual Hindi/English Web Speech API audio narration (TTS).
- **Weather & AQI Widget:** Live weather, humidity, wind, AQI badge, and 3-day forecast with city switching.
- **Discovery & Syndication:** Full-text search, IST date archive, RSS feed (`/rss.xml`), and XML sitemap (`/sitemap.xml`).
- **PWA Offline Support:** Installable web app with Workbox caching and offline reading fallback.

### 2. Newsroom CMS & CRM
- **6-Workspace Editorial Shell:** Overview, Newsroom, Media & Ticker, Job Applications, Website Editor, and Settings & Team.
- **Editorial Workflow:** `DRAFT` → `PENDING_REVIEW` → `CHANGES_REQUESTED` / `SCHEDULED` / `PUBLISHED` → `ARCHIVED` with revision history and HI↔EN translation assistance.
- **Visual Website Studio:** Desktop & Mobile live preview canvas, clickable section & story-seat inspector, preset templates, draft autosave, and publish/revert controls.
- **Recruitment & Audience CRM:** End-to-end Job Application & Journalist promotion desk (`/apply-job` → `/applicant` → 1-click promotion) plus Subscribers & Signups inbox with optional Resend email alerts.

---

## Planned & Future Roadmap (All-India Scale)

1. **Full PostgreSQL Query Migration:** Transitioning reads and writes from the current hybrid JSON store to indexed PostgreSQL queries (`pg_trgm` trigram search + cursor pagination) to support hundreds of daily articles and 100,000+ annual records.
2. **Server-Side Image Variant Pipeline:** Automated WebP compression and pre-generated `thumb`, `card`, and `hero` variants backed by S3 / Cloudflare R2 CDN delivery.
3. **Dynamic SSR / Open Graph Meta Injection:** Per-article social preview cards for WhatsApp, Facebook, and Google News (`news-sitemap.xml`).
4. **Interactive Digital E-Paper Viewer & AI News Assistant:** Feature-flagged modules for multi-edition e-paper reading and LLM-grounded editorial assistance.
