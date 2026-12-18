<div align="center">

<img src="assets/banners/hero-banner.webp" alt="DoRecord News Platform — Engineered by Hexatom & Aronar AI" width="100%" />

<br />
<br />

<img src="assets/branding/dorecord-logo.webp" alt="Do Record Official Logo" width="84" />

# Do Record (`https://dorecord.in`)

**Bilingual (English & Hindi Devanagari) Digital News Platform & Editorial CMS — Live in Production**

<p>
  <a href="https://dorecord.in">
    <img src="https://img.shields.io/badge/Visit_Live_Website-https%3A%2F%2Fdorecord.in-B91C1C?style=for-the-badge" alt="Visit Live Website — https://dorecord.in" />
  </a>
  <img src="https://img.shields.io/badge/Status-Live_in_Production-15803D?style=for-the-badge" alt="Status: Live in Production" />
  <img src="https://img.shields.io/badge/Languages-English_%2B_Hindi_Devanagari-1D4ED8?style=for-the-badge" alt="English and Hindi Devanagari" />
  <img src="https://img.shields.io/badge/Edge_Stack-Cloudflare_Workers_%2B_D1_%2B_ImageKit-0F172A?style=for-the-badge" alt="Cloudflare Workers, D1 and ImageKit" />
</p>

</div>

> **Repository Notice:** This public repository is a **documentation & visual portfolio showcase** for the **DoRecord** platform. The production application source code is maintained in a separate private repository. See [NOTICE.md](NOTICE.md).

---

## 1. Project Introduction

**Do Record** ([https://dorecord.in](https://dorecord.in)) is a production-deployed, custom-developed bilingual (**English & Hindi Devanagari**) digital news platform and editorial CMS designed for Bihar and pan-India public-interest journalism.

Built for fast mobile reading, regional district coverage, visual storytelling, and independent newsroom publishing, Do Record pairs a broadsheet reader experience with a role-based administrative suite on Cloudflare's edge network.

---

## 2. Live Production Previews

### Desktop Views (`1440×900` · [https://dorecord.in](https://dorecord.in))

| Live Broadsheet Homepage | Interactive Pan-India Coverage Map |
| :---: | :---: |
| <img src="assets/screenshots/desktop-home-live.png" alt="Do Record Live Desktop Homepage" width="100%" /> | <img src="assets/screenshots/desktop-about-india-map-live.png" alt="Do Record Interactive India Coverage Map (28 States & 8 UTs)" width="100%" /> |

| Visual Web Stories | Reader & Newsroom FAQ (`/faq`) |
| :---: | :---: |
| <img src="assets/screenshots/desktop-web-stories-live.png" alt="Do Record Visual Web Stories" width="100%" /> | <img src="assets/screenshots/desktop-faq-live.png" alt="Do Record FAQ Page" width="100%" /> |

### Mobile Views (`393×852`)

| Mobile Broadsheet Homepage | Mobile Video Reports & Dispatches |
| :---: | :---: |
| <img src="assets/screenshots/mobile-home-live.png" alt="Do Record Mobile Homepage" width="320" /> | <img src="assets/screenshots/mobile-videos-live.png" alt="Do Record Mobile Videos Page" width="320" /> |

---

## 3. Key Public-Facing Features

- **Bilingual Broadsheet (English & Hindi Devanagari):** Instant language switching, eye-friendly newsprint (`#FAF9F6`) and dark (`#0B0C0E`) reading themes, plus a dedicated Reading Settings dialog (typography, size, and motion preference controls).
- **Pan-India & Bihar Regional Coverage:** Interactive political map covering all **28 States & 8 Union Territories**, alongside dedicated Bihar district desks.
- **Breaking Wire & Visual Formats:** Continuous right-to-left Breaking News ticker, Trending carousel, 9:16 swipeable **Web Stories**, Video dispatches, Reels, Blogs, and chronological Date Archive.
- **Audio Narration & Offline PWA:** Built-in Hindi/English Web Speech TTS article reader, installable PWA manifest, and offline-resilient caching.
- **Reader Accounts, Recruitment & Transparency:** Free reader access with optional bookmarked accounts, `/apply-job` newsroom recruitment workflow, `/faq`, Privacy Policy, Terms of Use, Corrections & Grievance Policy, and structured SEO (`NewsArticle`, `Organization`, `WebSite`, `BreadcrumbList`, News & XML sitemaps).

---

## 4. Editorial CMS Capabilities (High-Level Overview)

- **Role-Based Editorial Workflow:** Structured permissions for administrators, managers, editors, and writers, including an Editorial Review Queue before publication.
- **Visual Website & Layout Management:** Live homepage section ordering, Breaking Ticker & Trending curation, Web Stories builder, and database-backed public page editing (About Us, FAQ, Policies).
- **Media & Recruitment Desk:** Centralized ImageKit CDN media library with toggleable editorial watermarks, applicant tracking, and customizable application form fields.

---

## 5. Technology Stack & High-Level Architecture

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router 7, GSAP + Lenis, VitePWA |
| **Edge Runtime & SSR** | Cloudflare Workers (API routing, SSR metadata & JSON-LD injection, security headers, `www` → apex 301 redirect) |
| **Database** | Cloudflare D1 (SQLite) with FTS5 full-text search |
| **Media & Delivery** | ImageKit CDN, Cloudflare Edge SSL/DNS, Resend transactional OTP, Cloudflare Turnstile |

```mermaid
flowchart LR
    Reader["Readers (Mobile & Desktop)"] -->|HTTPS| Edge["Cloudflare Workers Edge (https://dorecord.in)"]
    Edge -->|Static Assets & PWA| Client["React 19 + GSAP + Tailwind Client"]
    Edge -->|SQL & FTS5| D1["Cloudflare D1 Relational Database"]
    Edge -->|Media CDN| IK["ImageKit CDN"]
    Edge -->|Transactional OTP| Mail["Resend Email Delivery"]
```

---

## 6. Development Credits

<p align="center">
  <img src="assets/branding/brand-lockup-strip.webp" alt="DoRecord × Hexatom × Aronar AI" width="520" />
</p>

- **Platform Engineering & Architecture:** **Hexatom** and **Aronar AI**
- **Editorial Direction & Publishing:** **Do Record Editorial Team** (`hey@dorecord.in`)
- **Project Status:** **Live in production** at **[https://dorecord.in](https://dorecord.in)**
