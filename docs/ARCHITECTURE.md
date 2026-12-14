# Technical Architecture — Edge Runtime & System Topology

[Back to Showcase Overview](../README.md) · [Media Infrastructure](MEDIA_INFRASTRUCTURE.md) · [Security Overview](SECURITY_OVERVIEW.md)

---

## 1. High-Level System Architecture

DoRecord operates as a cohesive cloud-native web platform backed by edge serverless compute, an edge relational SQL database, and a dedicated media transformation CDN.

<div align="center">
  <img src="../assets/diagrams/system-architecture.webp" alt="DoRecord High-Level System Architecture" width="100%" />
</div>

```mermaid
flowchart TB
    Users["Readers & Newsroom Administrators<br/>(Desktop, Tablet & Mobile PWA)"] --> Front["DoRecord Public Website & Admin CMS<br/>(React 19 + TypeScript + Vite SPA)"]
    Front --> Edge["Cloudflare Workers & Edge Gateway<br/>(Static Assets + REST APIs + SSR SEO + Cron Triggers)"]
    Edge --> DB["Cloudflare D1 Relational Database<br/>(Articles, Layouts, Site Pages, Categories, Media Registry, Roles)"]
    Edge --> CDN["ImageKit Media Infrastructure<br/>(18 Categorised Folders + WebP Compression + Transparent Watermark)"]
    CDN --> Delivery["Optimised Content Delivery Worldwide"]
    DB --> Delivery
```

---

## 2. Architectural Separation of Concerns

| Tier | Responsibility | Engineering Characteristics |
| :--- | :--- | :--- |
| **Presentation Tier** | Responsive public broadsheet, interactive carousels, Web Stories, audio narration reader, and 6-workspace Admin CMS | Modular React 19 UI, route-level lazy loading, Light/Dark CSS custom properties, error boundaries, zero Admin exposure in public menus |
| **Motion & Scroll Tier** | Public page smooth scroll, reveal choreography, and touch-safe automatic carousels | Single unified `gsap.ticker` clock on public views with clean OS reduced-motion adherence, user preference controls, and strict Admin CMS bypass |
| **Edge Application & API Tier** | Request validation, role-based access enforcement, server-side Open Graph metadata injection, XML syndication, and scheduled publishing maintenance | Cloudflare Workers edge runtime handling public feeds, private admin operations, and automated maintenance crons |
| **Relational Data Tier** | Durable persistence for articles, draft layout versions, editable website pages, taxonomy, recruitment records, audit history, and media inventory | Cloudflare D1 SQL database organized cleanly across versioned relational migrations with draft/publish isolation |
| **Media & Delivery Tier** | Image uploads, format optimization, responsive resizing, and consistent corner brand watermarking | ImageKit CDN backed by 18 structured media folders and zero-reference orphaned asset cleanup |

---

## 3. Production Infrastructure Topology

<div align="center">
  <img src="../assets/infographics/production-infrastructure.webp" alt="DoRecord Production Infrastructure Overview" width="100%" />
</div>

- **Edge Hosting & Compute:** Built SPA bundles and serverless backend handlers are co-hosted on Cloudflare infrastructure for single-origin request delivery without cross-domain API CORS latency.
- **Database Isolation:** Layout studio changes and database-backed website pages maintain separate `draft` and `live` versions so in-progress newsroom edits never affect the live public site until explicitly published.
- **Domain & DNS Readiness:** Engineered for custom domain integration (`dorecord.in`) via Cloudflare DNS and SSL/TLS encryption.

> **Security Note:** Internal API paths, SQL column identifiers, environment configurations, and administrative access mechanics are intentionally omitted from public portfolio documentation.
