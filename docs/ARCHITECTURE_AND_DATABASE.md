# System Architecture & Database Plan

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router v7 |
| **Motion & Carousels** | GSAP + ScrollTrigger, Lenis (public-only smooth scroll), Embla Carousel |
| **Backend** | Node.js, Express, Zod schema validation |
| **PWA** | Workbox (`vite-plugin-pwa`) |
| **Database & Storage** | Hybrid atomic JSON store + PostgreSQL (`pgcrypto`, `pg_trgm`, RLS) & S3-compatible object storage |

---

## High-Level System Architecture

```text
Reader / Admin Browser (PWA)
        │
        ▼ HTTPS / REST + HttpOnly Session Cookies + CSRF Guard
Express API & Static/SSR Gateway
        ├── Public Content APIs (/api/home, /api/articles, /api/search, /api/weather)
        ├── Role-Scoped CMS APIs (/api/admin/stories, /api/admin/layout, /api/admin/media)
        ├── Recruitment & Auth APIs (/api/auth/unified-login, /api/jobs/*)
        └── Persistence Layer (Hybrid JSON Store + PostgreSQL / S3 Sync)
```

---

## Database Architecture & All-India Scaling Plan

### Current Relational Schema (`PostgreSQL`)
- **Identity & Security:** `users` (role-based access + brute-force lockout), `sessions` (SHA-256 revocable tokens), `audit_log`.
- **Content & Media:** `categories`, `articles` (JSONB content blocks, bilingual language tags, GIN trigram title index, view/share/rating counters, revision history), `media` (MIME & dimension metadata).
- **Layout & Engagement:** `layout_state` (draft, live, and versioned JSONB section layouts), `opinions`, `newsletter_subscribers`, `site_settings`.
- **Row-Level Security (RLS):** Enabled on core public tables (`articles`, `categories`, `layout_state`).

### Future Hosting, API & Scale Plan (100,000+ Records/Year)
To support an **All-India newsroom** publishing hundreds of daily articles:
1. **Primary Read/Write PostgreSQL:** Indexed cursor pagination on `(status, published_at DESC)` and `(category_id, status, published_at DESC)` with `pg_trgm` bilingual search.
2. **Object Storage & Edge CDN:** S3 / Cloudflare R2 for pre-resized WebP media variants with global CDN caching.
3. **Stateless API & Caching Tier:** Distributed rate limiting, Redis/edge response caching for `/api/home`, and horizontal Node.js scaling.
4. **Dynamic SEO & Syndication:** Server-injected Open Graph meta tags for `/article/:slug` and automated 48-hour Google News XML sitemaps.
