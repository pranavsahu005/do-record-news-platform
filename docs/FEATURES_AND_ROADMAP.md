# Features & Product Roadmap — All-India News Management Platform

[Back to Showcase Overview](../README.md) · [Architecture & Database Plan](ARCHITECTURE_AND_DATABASE.md) · [Design System & UX](DESIGN_AND_UX.md)

**Do Record** (`dorecord.in`) is engineered as an **All-India Digital News Management Platform & Newsroom CRM**, uniting public broadsheet publishing, a no-code Visual Website Studio, multimedia storytelling, and newsroom recruitment in one platform.

---

## 1. Implemented Features (Verified in Production Codebase)

### Public Reader Experience
- **Layout-Driven Broadsheet (`/`):** Hero Lead Bento, Desk Dispatches, Curved-Mask Inertial Visual Carousel (supporting images and muted looping clips), Trending `#01–#10`, regional/district hubs, Web Stories strip, Video Reports, and Instagram Reels.
- **Article Reader (`/news/:slug`, `/article/:slug`):** Canonical article routes with 5-star reader ratings, cloud-synced bookmarks, reading progress hairline, reader typography controls (font size, line spacing, reading surface tint), and bilingual Hindi/English Web Speech API audio narration (TTS).
- **Weather & AQI Widget:** Live weather, humidity, wind, AQI classification, and 3-day forecast via `/api/weather` with city switching and offline fallback.
- **Discovery & Syndication:** Instant FTS5 search (`/search`), IST date archive (`/archive`), RSS feed (`/rss.xml`), XML sitemap (`/sitemap.xml`), Google News sitemap (`/news-sitemap.xml`), and server-injected Open Graph metadata (`/news/:slug`).
- **PWA Offline Support:** Installable web app with Workbox caching (`NetworkFirst` for news APIs, `StaleWhileRevalidate` for media, `CacheFirst` for fonts, uncached HTML navigation for immediate updates) and offline fallback.

### Newsroom CMS & CRM
- **6-Workspace Editorial Shell:** Overview, Newsroom, Media & Ticker, Job Applications, Website Editor, and Settings & Team (with permanent editorial retention and ZIP backup export).
- **Editorial Lifecycle:** `DRAFT` -> `PENDING_REVIEW` -> `CHANGES_REQUESTED` / `SCHEDULED` / `PUBLISHED` -> `ARCHIVED` with revision history and HI<->EN translation assistance.
- **ImageKit Media Pipeline:** Direct signed upload intents, client-side WebP optimization, responsive `srcset` delivery, and centralized editorial watermarking.
- **Visual Website Studio:** Desktop & Mobile live preview canvas, clickable section & story-seat inspector, Manual Placement Room, preset templates, draft autosave, and publish/revert controls.
- **Recruitment & Audience CRM:** End-to-end Job Application & Journalist promotion desk (`/apply-job` -> `/applicant` -> 1-click promotion) plus Subscribers & Signups inbox with optional Resend email alerts.

---

## 2. Opt-In & Future Capabilities

- **AI News Assistant:** The toggleable chat widget (`enableAiChatbot`, default `false`) uses deterministic D1-grounded search so no unverified LLM claims are emitted.
- **Digital E-Paper Viewer:** Multi-edition PDF/page e-paper reader planned for future expansion.
