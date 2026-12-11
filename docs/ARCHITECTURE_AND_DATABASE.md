# System Architecture & Database Plan

[Back to Showcase Overview](../README.md) · [Features & Roadmap](FEATURES_AND_ROADMAP.md) · [Design System & UX](DESIGN_AND_UX.md)

---

## 1. Technology Stack

| Layer | Technologies | Purpose |
| --- | --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router v7 | Broadsheet SPA, role dashboards, and Visual Website Studio |
| **Motion & Media** | GSAP (`ScrollTrigger`), Lenis, Embla Carousel, Lucide React | Public scroll choreography, inertial curved carousel, SVG icons |
| **Backend** | Node.js, Express, `tsx`, Zod | REST APIs, `scrypt` auth, CSRF & rate limiting, magic-byte validation |
| **PWA** | Workbox (`vite-plugin-pwa`) | Offline caching and installable mobile/desktop experience |
| **Database** | Atomic JSON Store (current) + PostgreSQL Schema (`pgcrypto`, `pg_trgm`, RLS) | Hybrid persistence with planned full PostgreSQL cutover |

---

## 2. Current vs. Planned Data Architecture

### Current Runtime Flow
- Express (`server.ts`) serves both the Vite/static client and REST APIs.
- Runtime state is held in memory and persisted atomically to JSON, with optional asynchronous write-mirroring to InsForge PostgREST/S3.

### Planned All-India PostgreSQL Architecture
To support **hundreds of daily articles** and **100,000+ annual records** across national, state, and district desks:

1. **Indexed Relational Reads & Writes:**
   - Composite indexes on `articles(status, published_at DESC)` and `articles(category_id, status, published_at DESC)` for fast cursor pagination.
   - `pg_trgm` GIN index on `articles(title gin_trgm_ops)` for fast Hindi Devanagari and Latin transliteration search.
2. **Row-Level Security (RLS):** Enabled on core public tables (`articles`, `categories`, `layout_state`).
3. **Media & CDN Pipeline:** Offload uploads from local disk to S3 / Cloudflare R2 with pre-generated WebP variants (`thumb`, `card`, `hero`) behind an edge CDN.
4. **Horizontal Compute Scaling:** Move rate-limiting buckets and response caching (`/api/home`) to Redis so multiple stateless Node.js instances can run behind a load balancer.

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
