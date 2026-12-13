<div align="center">

<img src="assets/hero-showcase.svg" alt="Do Record — All-India News Management Platform &amp; CRM" width="100%" />

<br /><br />

[![Platform](https://img.shields.io/badge/Platform-All--India%20News%20CMS%20%26%20CRM-B91C1C?style=for-the-badge)](docs/FEATURES_AND_ROADMAP.md)
[![Bilingual](https://img.shields.io/badge/Bilingual-English%20%2B%20Hindi%20Devanagari-5C1628?style=for-the-badge)](docs/DESIGN_AND_UX.md)
[![Architecture](https://img.shields.io/badge/Architecture-React%2019%20%2B%20Cloudflare%20Workers%20%2B%20D1-1F1F23?style=for-the-badge)](docs/ARCHITECTURE_AND_DATABASE.md)
[![License](https://img.shields.io/badge/License-Commercial%20Proprietary-9E1B32?style=for-the-badge)](#-copyright--licensing)

<br />

[Product Overview](#-1-all-india-news-management-platform) •
[Visual Showcase](#-3-visual-showcase--product-previews) •
[Architecture](#-4-system--frontend-architecture) •
[Workflows & RBAC](#-5-editorial-workflow--role-based-access) •
[Database ER](#-6-database-architecture--er-model) •
[All-India Scale](#-8-performance-security--all-india-scalability) •
[Ecosystem](#-10-contributors-founder--ecosystem)

</div>

<img src="assets/section-divider.svg" alt="" width="100%" />

> **Commercial Showcase Notice:** This public repository is a **technical architecture portfolio and client product showcase** for **Do Record** (`dorecord.in`). Proprietary application source code, environment secrets, credentials, and live datasets are maintained strictly inside a private repository.

---

## 1. All-India News Management Platform

**Do Record** is an enterprise-grade, **All-India Digital News Management Platform & Newsroom CRM** engineered for national media networks, multi-bureau digital newspapers, and regional journalism desks.

Instead of stitching together fragile CMS plugins, separate recruitment forms, and manual homepage edits, Do Record unifies **four core systems** into one cohesive platform:

1. **Bilingual Digital Broadsheet:** High-contrast English & Hindi Devanagari reading experience with Light/Dark parity, district/state hubs, Web Speech API audio narration (TTS), and offline PWA caching.
2. **No-Code Visual Website Studio:** Shopify/Canva-inspired click-to-edit homepage builder with Desktop/Mobile live preview, Draft/Publish state, Seat-Booking story pickers, and version revert.
3. **4-Role Editorial & Operations CRM:** Role-scoped workspaces (`Super Admin`, `Manager / Editor`, `Journalist`, `Job Applicant`) plus an integrated Subscribers & Signups mail inbox.
4. **Newsroom Recruitment Pipeline:** Built-in `/apply-job` portal with server-side magic-byte resume validation, live 4-step applicant tracking, editor-applicant messaging, and one-click promotion to `JOURNALIST`.

---

## 2. Key Capabilities & Feature Map

<div align="center">
  <img src="assets/feature-map.svg" alt="Do Record Product Feature Map" width="100%" />
</div>

---

## 3. Visual Showcase & Product Previews

All screenshots below are captured directly from the live Do Record broadsheet and admin studio interfaces.

### Public Broadsheet & Reader Experience

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/desktop-home-light.png" alt="Desktop Broadsheet Light Mode" />
      <br /><strong>Broadsheet Front Page — Light Mode (<code>#FAF9F6</code>)</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/desktop-home-dark.png" alt="Desktop Broadsheet Dark Mode" />
      <br /><strong>Broadsheet Front Page — Dark Mode (<code>#0B0C0E</code>)</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/desktop-article-tts.png" alt="Article Reader with Audio TTS" />
      <br /><strong>Article Reader + Bilingual Audio Narration (TTS)</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/desktop-web-stories.png" alt="Full-Screen Web Stories" />
      <br /><strong>Full-Screen Tap-Through Web Stories</strong>
    </td>
  </tr>
</table>

### Newsroom Admin Panel & Mobile Experience

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/desktop-admin-visual-editor.png" alt="Visual Website Studio" />
      <br /><strong>Visual Website Studio (Click-to-Edit Bento Canvas)</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/desktop-admin-ticker.png" alt="Breaking Ticker and Trending Manager" />
      <br /><strong>Breaking Ticker &amp; Trending #01–#10 Workbench</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/mobile-home.png" alt="Mobile Reader View" />
      <br /><strong>Mobile Broadsheet Experience</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/mobile-admin.png" alt="Mobile Admin Desk" />
      <br /><strong>Mobile Newsroom Operations</strong>
    </td>
  </tr>
</table>

---

## 4. System & Frontend Architecture

### A. System Architecture & Request Lifecycle

```mermaid
flowchart LR
    U["Public Readers & Staff<br/>(Desktop / Mobile PWA)"] -->|HTTPS + HttpOnly Cookie / Bearer| W["Cloudflare Workers Edge Gateway<br/>(CSRF Guard + Rate Limiter + SSR Meta)"]
    W -->|Static Assets & SPA| A["Cloudflare Assets<br/>(React 19 + Workbox PWA)"]
    W -->|Edge SQL + FTS5 Search| D["Cloudflare D1 Database<br/>(Stories, RBAC, Layout, Audit)"]
    W -->|Signed Upload Intents & Transforms| IK["ImageKit Media CDN<br/>(WebP + Responsive Srcset + Watermark)"]
```

### Frontend Component & State Flow
- **Root Shell (`AppProvider` + `SmoothScrollProvider`):** Centralizes theme (`light` / `dark`), bilingual UI dictionary (`en` / `hi`), reader typography variables, bookmarks, and in-memory session state (`authToken`, `readerToken`, `applicantToken`).
- **Public-Only Motion Layer:** Lenis smooth scrolling (`respectReducedMotion: false` when explicitly enabled, `syncTouch: false` for native mobile touch), GSAP `ScrollTrigger` reveals, and the curved visual carousel run on one synchronized `gsap.ticker` clock on public routes while remaining bypassed on `/admin`, `/manager`, `/journalist`, `/applicant`, `/login`, and when reduced motion is active (`auto` / `normal` / `reduced` persisted preferences).
- **Admin Workspace Shell:** Role-scoped workspaces (*Overview*, *Newsroom*, *Media & Ticker*, *Job Applications*, *Website Editor*, *Settings & Team*) with URL `?tab=` persistence, Manual Placement Room, and permanent editorial retention.

---

## 5. Editorial Workflow & Role-Based Access

### B. Editorial Publishing Pipeline

```mermaid
flowchart LR
    J["Journalist<br/>(Write Story + HI/EN Translate)"] --> D["DRAFT"]
    D -->|Submit| R["PENDING_REVIEW"]
    R -->|Needs Edits| C["CHANGES_REQUESTED"]
    C --> D
    R -->|Manager / Editor Approval| S["SCHEDULED<br/>(IST Cron Tick)"]
    R -->|Immediate Publish| P["PUBLISHED"]
    S --> P
    P --> L["Public Broadsheet<br/>(RSS + Sitemap + Ticker)"]
    P -->|Retire| A["ARCHIVED"]
```

### C. Role-Based Access Control (RBAC)

<div align="center">
  <img src="assets/rbac-matrix.svg" alt="Role-Based Access Control Matrix" width="100%" />
</div>

---

## 6. Database Architecture & ER Model

### D. Entity-Relationship Model

> **Production Edge Architecture:** Do Record runs on **Cloudflare Workers + Cloudflare D1 (SQLite Edge + FTS5)** with **Cloudflare Static Assets** and **ImageKit CDN** for direct signed uploads, WebP delivery, responsive `srcset` sizing, and centralized editorial watermarking.

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : "authenticates"
    USERS ||--o{ ARTICLES : "authors"
    USERS ||--o{ AUDIT_LOG : "records"
    CATEGORIES ||--o{ ARTICLES : "categorizes"
    MEDIA ||--o{ ARTICLES : "illustrates"
    ARTICLES }o--o{ LAYOUT_STATE : "booked into slots"

    USERS {
        text id PK
        text user_id UK
        text role
        boolean is_active
        boolean can_publish_direct
    }
    SESSIONS {
        text token_hash PK
        text user_id FK
        timestamptz expires_at
        timestamptz revoked_at
    }
    CATEGORIES {
        text id PK
        text slug UK
        text name_hi
        text name_en
        text color_hex
    }
    ARTICLES {
        text id PK
        text slug UK
        text title
        jsonb blocks
        text category_id FK
        text region_tag
        text language
        text author_id FK
        text status
        bigint view_count
    }
    MEDIA {
        text id PK
        text uploader_id
        text storage_provider
        text url
        text mime
    }
    LAYOUT_STATE {
        text page_key PK
        int draft_version
        int live_version
        jsonb draft_sections
        jsonb live_sections
    }
    OPINIONS {
        text id PK
        text status
        text message
    }
    NEWSLETTER_SUBSCRIBERS {
        text id PK
        text email UK
    }
    AUDIT_LOG {
        text id PK
        text actor_user_id FK
        text action
        text entity_type
    }
```

---

## 7. Technology Stack & Feature Matrix

### Core Technologies

<div align="center">
  <img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,nodejs,express,postgres,git&theme=dark" alt="Technology Stack Icons" />
</div>

<br />

| Layer | Stack | Role |
| :--- | :--- | :--- |
| **Frontend UI** | React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router v7 | SPA broadsheet, role dashboards, and Visual Website Studio |
| **Motion & Media** | GSAP (`ScrollTrigger`), Lenis, Embla Carousel, Lucide React | Public scroll reveals, unified `gsap.ticker` clock, curved inertial carousel, iconography |
| **Edge Backend & Validation** | Cloudflare Workers, Cloudflare Assets, Zod | Modular edge REST APIs, SSR Open Graph meta, CSRF & D1 rate limiting, RSS/Sitemap/News Sitemap |
| **Edge Database & Search** | Cloudflare D1 (SQLite Edge + FTS5) | Relational stories, RBAC, sessions, layouts, media registry, audit log, and scheduled cron jobs |
| **Media CDN & PWA** | ImageKit CDN, Workbox (`vite-plugin-pwa`), Web Speech API | Direct signed WebP uploads, editorial watermarking, offline caching, and bilingual audio narration |

### Implemented vs. Planned Capabilities

| Feature / Component | Status | Technical Reality |
| :--- | :---: | :--- |
| Bilingual Broadsheet, District Hubs, Search & IST Archive | **Implemented** | Live in React SPA + Cloudflare Workers & D1 FTS5 |
| Visual Website Studio (Visual, Sections, Manual Placement Room) | **Implemented** | Click-to-edit canvas + inspector backed by `layout_state` with optimistic locking & revert |
| 4-Role Staff Auth, Unified Login, Recovery Codes & Recruitment Desk | **Implemented** | PBKDF2-SHA256 auth, `HttpOnly` cookie + CSRF guard, single-use recovery codes |
| Curved Visual Carousel, Web Stories, Videos/Reels & TTS | **Implemented** | `gsap.ticker` glide + Embla touch-safe carousels + Web Speech API |
| ImageKit Direct Upload, WebP Variants & Editorial Watermarking | **Implemented** | Signed upload intents, responsive `srcset`, centralized `do-record-in.webp` overlay |
| Dynamic SSR Open Graph Meta, `rss.xml`, `sitemap.xml` & `news-sitemap.xml` | **Implemented** | Edge HTML meta/JSON-LD injection + 48-hour Google News XML feed |
| PWA Service Worker & Subscribers/Signups Inbox | **Implemented** | Workbox caching (uncached HTML for instant updates) + optional Resend email alerts |
| AI News Assistant | **Opt-In / Off by Default** | Toggleable chat widget grounded in published D1 stories (`enableAiChatbot` default `false`) |
| Digital E-Paper Viewer | **Planned** | Multi-edition PDF/page e-paper reader for post-launch phase |

---

## 8. Performance, Security & All-India Scalability

### Security Controls (Implemented)
- **Password & Session Hygiene:** Salted PBKDF2-SHA256 (100,000 iterations) with automatic migration from legacy `scrypt` hashes; `HttpOnly` staff session cookies (`SameSite=None; Secure; Partitioned` on HTTPS, `SameSite=Lax` locally) with CSRF `X-Requested-With` / same-origin checks; single-use SHA-256 hashed emergency recovery codes; zero tokens stored in `localStorage`.
- **Upload & Embed Safety:** Signed server-authorized upload intents, magic-byte inspection for resumes (`PDF`, `DOCX`, `DOC` served with `Content-Disposition: attachment`), and allowlisted embed domains (`youtube-nocookie.com`, `instagram.com`, `facebook.com`).

### E. Production Edge Deployment Architecture

```mermaid
flowchart TB
    R["All-India Readers<br/>(Web &amp; Mobile PWA)"] --> CF["Cloudflare Edge Network<br/>(Workers + Static Assets + Security Headers)"]
    CF --> SSR["Edge SSR Meta &amp; Sitemaps<br/>(/news/:slug, /rss.xml, /news-sitemap.xml)"]
    CF --> D1["Cloudflare D1 Edge SQL + FTS5<br/>(Stories, RBAC, Layouts, Cron)"]
    CF --> IK["ImageKit Media CDN<br/>(Signed Uploads + WebP + Watermark)"]
```

To scale reliably to **hundreds of daily articles and 100,000+ annual records across India**:
- **Indexed PostgreSQL Queries:** Replace in-memory JSON array scans with composite indexes on `(status, published_at DESC)` and `(category_id, status, published_at DESC)`, plus `pg_trgm` GIN indexes for bilingual Hindi/Latin search.
- **Pre-Generated WebP Variants:** Derive `thumb`, `card`, and `hero` sizes on upload and serve via S3/R2 + CDN.
- **Route-Level Code Splitting & SSR Meta:** Lazy-load admin studio bundles and inject per-article Open Graph tags server-side for social sharing and Google News (`news-sitemap.xml`).

---

## 9. Development Roadmap & Supporting Docs

| Document | Focus |
| :--- | :--- |
| [Features & Product Roadmap](docs/FEATURES_AND_ROADMAP.md) | Detailed live capabilities, recruitment workflow, and phased national roadmap |
| [Architecture & Database Plan](docs/ARCHITECTURE_AND_DATABASE.md) | Component architecture, PostgreSQL schema design, indexing, and scaling strategy |
| [Design System & UX Principles](docs/DESIGN_AND_UX.md) | Editorial palette tokens, Devanagari typography ergonomics, and motion accessibility |

---

## 10. Contributors, Founder & Ecosystem

### Contributors

| Contributor | GitHub Profile |
| :--- | :--- |
| **Pranav Raj Sahu** | [@pranavsahu005](https://github.com/pranavsahu005) |
| **Futures17** | [@futures17](https://github.com/futures17) |
| **Aarush** | [@aarushxox](https://github.com/aarushxox) |

### Founder & Ecosystem

| Category | Links |
| :--- | :--- |
| **Founder Profile** | [Portfolio](https://pranav005-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/pranav-sahu-bb86b8234) · [Devpost](https://devpost.com/pranavsahu005) · [Instagram](https://www.instagram.com/the_future_of_explainer) |
| **Hexatom & Aronar AI Ecosystem** | [Hexatom](https://hexatom-org.vercel.app/) · [Aronar AI](https://aronar-ai.vercel.app/) · [Wear Tome](https://weartome.in/) |
| **Commercial & Product Inquiries** | `editorial@dorecord.in` · `https://dorecord.in` |

---

## 11. Copyright & Licensing

**Copyright © 2026 Pranav Raj Sahu · Hexatom Team / Aronar AI. All Rights Reserved.**

This repository is a proprietary commercial product showcase. No open-source license (including MIT) is granted for the underlying application source code, design assets, or newsroom workflows. For commercial licensing, enterprise newsroom deployments, or partnership inquiries, contact `editorial@dorecord.in`.
