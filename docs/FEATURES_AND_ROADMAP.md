# Features & Product Roadmap

## Implemented Capabilities

### 1. Public News Platform
- **Dynamic Homepage:** Layout-driven broadsheet with Hero Lead Bento, Desk Dispatches, Curved-Mask Visual Carousel, Trending `#01–#10`, District Feeds (12 Bihar districts), Web Stories strip, Video Reports, and Instagram Reels.
- **Article Reader:** Canonical `/news/:slug` and `/article/:slug` routes, 5-star reader ratings, bookmarking, reading progress bar, typography controls (font size, line spacing, surface tint), and bilingual Hindi/English Web Speech API audio narration.
- **Weather & AQI Widget:** Live weather, humidity, wind, AQI badge, and 3-day forecast with city switching.
- **Discovery & Syndication:** Full-text search, IST date archive, RSS feed (`/rss.xml`), and XML sitemap (`/sitemap.xml`).
- **PWA Offline Support:** Installable web app with offline reading fallback.

### 2. Newsroom CMS & Admin Panel
- **6-Workspace Editorial Shell:** Overview, Newsroom, Media & Ticker, Job Applications, Website Editor, and Settings & Team.
- **Editorial Workflow:** `DRAFT` → `PENDING_REVIEW` → `CHANGES_REQUESTED` / `SCHEDULED` / `PUBLISHED` → `ARCHIVED` with revision history and HI↔EN translation assistance.
- **Visual Website Studio:** Desktop & Mobile live preview canvas, clickable section & story-seat inspector, preset templates, draft autosave, and publish/revert controls.
- **Audience & Recruitment:** Subscribers & Signups inbox (with optional email alerts) and an end-to-end Job Application & Journalist promotion desk.

---

## Planned & Future Roadmap

1. **Full PostgreSQL Query Migration:** Transitioning from local/hybrid persistence to indexed PostgreSQL queries (`pg_trgm` trigram search and cursor pagination) to support All-India scale (hundreds of daily articles, 100,000+ records/year).
2. **Server-Side Image Variant Pipeline:** Automated WebP optimization and pre-generated `thumb`, `card`, and `hero` variants backed by S3/R2 object storage.
3. **Dynamic SSR / Open Graph Meta Injection:** Per-article social preview cards for WhatsApp, Facebook, and Google News (`news-sitemap.xml`).
4. **E-Paper Viewer & AI News Assistant:** Interactive digital e-paper edition viewer and LLM-grounded editorial assistant.
