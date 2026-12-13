# System Architecture & Database Plan

[Back to Showcase Overview](../README.md) · [Features & Roadmap](FEATURES_AND_ROADMAP.md) · [Design System & UX](DESIGN_AND_UX.md)

---

## 1. Technology Stack

| Layer | Technologies | Purpose |
| --- | --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router v7 | Broadsheet SPA, role dashboards, and Visual Website Studio |
| **Motion & Media** | GSAP (`ScrollTrigger`), Lenis, Embla Carousel, Lucide React | Public scroll choreography, inertial curved carousel, SVG icons |
| **Backend** | Cloudflare Workers, TypeScript, Zod | Modular edge REST APIs, PBKDF2-SHA256 auth, CSRF & D1 rate limiting, SSR Open Graph meta |
| **Media CDN** | ImageKit | Signed direct uploads, WebP compression, responsive `srcset`, editorial watermarking |
| **PWA** | Workbox (`vite-plugin-pwa`) | Offline caching (uncached HTML for instant updates) and installable mobile/desktop experience |
| **Database** | Cloudflare D1 (SQLite Edge + FTS5) | Edge relational database with full-text search, audit trail, and cron maintenance |

---

## 2. Production Data Architecture

### Edge Runtime Flow
- Cloudflare Workers serves modular REST APIs (`/api/*`), dynamic SSR metadata (`/news/:slug`, `/article/:slug`), syndication feeds (`/rss.xml`, `/sitemap.xml`, `/news-sitemap.xml`), and static SPA assets via Cloudflare Assets.
- Cloudflare D1 stores articles, FTS5 search index, categories, regional editions, users, sessions, recovery codes, layouts, media registry, recruitment applications, and audit logs.
- Scheduled Cloudflare Cron triggers publish scheduled dispatches every 10 minutes and run daily maintenance checks without deleting editorial history.

---

## 3. Core Database Entities (`server/schema.sql`)

| Table | Role | Key Columns |
| :--- | :--- | :--- |
| `users` | Staff accounts & RBAC | `id` (PK), `user_id` (UK), `role`, `is_active`, `can_publish_direct` |
| `sessions` | Revocable staff sessions | `token_hash` (PK), `user_id` (FK), `expires_at`, `revoked_at` |
| `categories` | Editorial & regional taxonomy | `id` (PK), `slug` (UK), `name_hi`, `name_en`, `color_hex` |
| `articles` | Bilingual stories & metadata | `id` (PK), `slug` (UK), `blocks` (JSONB), `category_id` (FK), `status`, `view_count` |
| `media` | Uploaded asset registry | `id` (PK), `uploader_id`, `storage_provider`, `url`, `mime` |
| `layout_state` | Visual Studio draft & live state | `page_key` (PK), `draft_version`, `live_version`, `draft_sections`, `live_sections` |
| `opinions` | Reader feedback inbox | `id` (PK), `status`, `message`, `created_at` |
| `newsletter_subscribers` | Briefing subscribers | `id` (PK), `email` (UK), `created_at` |
| `site_settings` | Global configuration | `id` (PK, singleton), `payload` (JSONB) |
| `audit_log` | Immutable action trail | `id` (PK), `actor_user_id`, `action`, `entity_type`, `entity_id` |
