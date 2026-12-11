# System Architecture & Database Plan

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router v7 |
| **Motion & Carousels** | GSAP + ScrollTrigger, Lenis (public-only smooth scroll), Embla Carousel |
| **Backend** | Node.js, Express, Zod schema validation |
| **PWA** | Workbox (`vite-plugin-pwa`) |
| **Database & Storage** | Hybrid atomic JSON store + PostgreSQL (`pg_trgm` + RLS) & S3-compatible object storage |

---

## High-Level System Architecture

```text
Reader / Admin Browser (PWA)
        │
        ▼ HTTPS / REST + HttpOnly Session Cookies
Express API & SSR/Static Gateway
        ├── Public Content APIs (/api/home, /api/articles, /api/search, /api/weather)
        ├── Role-Scoped CMS APIs (/api/admin/stories, /api/admin/layout, /api/admin/media)
        ├── Recruitment & Auth APIs (/api/auth/unified-login, /api/jobs/*)
        └── Persistence Layer (Hybrid JSON Store + PostgreSQL / S3 Sync)
```

---

## Database Architecture & Scaling Plan

### Current Schema Design
The relational PostgreSQL schema (`pgcrypto`, `pg_trgm`) models:
- **Identity & Security:** `users` (role-based access + lockout tracking), `sessions` (SHA-256 revocable tokens), `audit_log`.
- **Content & Media:** `categories`, `articles` (JSONB content blocks, bilingual language tags, GIN trigram title index, view/share/rating counters, revision history), `media` (MIME & dimension metadata).
- **Layout & Engagement:** `layout_state` (draft, live, and versioned JSONB section layouts), `opinions`, `newsletter_subscribers`, `site_settings`.
- **Row-Level Security (RLS):** Enabled on core public tables (`articles`, `categories`, `layout_state`).

### Future All-India Scale Architecture
To support hundreds of daily articles and 100,000+ annual records:
1. **Primary Read/Write PostgreSQL:** Indexed cursor pagination on `(status, published_at DESC)` and `(category_id, status, published_at DESC)` with `pg_trgm` bilingual search.
2. **Object Storage & CDN:** S3 / Cloudflare R2 for pre-resized WebP media variants with edge caching.
3. **Stateless API Tier:** Distributed rate limiting and session validation so multiple backend instances can scale horizontally.
