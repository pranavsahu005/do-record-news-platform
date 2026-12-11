<div align="center">

<img src="screenshots/app-showcase-banner.png" alt="Do Record — All-India Digital News Platform & Newsroom CMS" width="100%" />

# Do Record — All-India News Management Platform & CRM

**A Bilingual (English & Hindi Devanagari) Digital Broadsheet, No-Code Visual Website Studio, and Role-Based Newsroom CRM built for National & Regional Media Houses across India.**

[![Platform](https://img.shields.io/badge/Platform-All--India%20News%20CMS%20%26%20CRM-B91C1C?style=for-the-badge)](docs/FEATURES_AND_ROADMAP.md)
[![Languages](https://img.shields.io/badge/Bilingual-English%20%2B%20%E0%A4%B9%E0%A4%BF%E0%A4%A8%E0%A5%8D%E0%A4%A6%E0%A5%80-5C1628?style=for-the-badge)](docs/DESIGN_AND_UX.md)
[![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-1F1F23?style=for-the-badge)](docs/ARCHITECTURE_AND_DATABASE.md)
[![License](https://img.shields.io/badge/License-Commercial%20Proprietary-9E1B32?style=for-the-badge)](#-copyright--licensing)

[Overview](#-30-second-product-overview) • [Visual Showcase](#-visual-showcase) • [Capabilities](#-platform-capabilities) • [Roadmap](#-implemented-vs-planned-features) • [Architecture](#-architecture--all-india-scale) • [Ecosystem](#-founder--ecosystem)

</div>

---

> **Commercial Showcase Notice:** This public repository presents the product architecture, UI/UX previews, and technical roadmap of **Do Record** (`dorecord.in`) for clients and partners. Proprietary source code, credentials, and live datasets are maintained privately.

---

## 🎯 30-Second Product Overview

**Do Record** replaces fragmented WordPress plugins, slow mobile templates, and disconnected spreadsheets with **one unified News Management Platform & CRM**:

| For Readers (Public Broadsheet) | For Editors (Visual Website Studio) | For Newsroom Leaders (CRM & Hiring) |
| :--- | :--- | :--- |
| Fast, calm, newspaper-grade reading in **English & Hindi** with Light/Dark themes | **Click-to-edit homepage builder** with live Desktop/Mobile preview & Draft/Publish | **4-role access control** (`Super Admin`, `Manager/Editor`, `Journalist`, `Applicant`) |
| **Audio Narration (TTS)**, typography scaling, bookmarks, Weather/AQI, and offline PWA | **Seat-Booking slot control** for Hero Lead, Trending `#01–#10`, and Regional Feeds | Built-in **Recruitment Desk** (`/apply-job` → status tracker → 1-click Journalist promotion) |
| **Curved Visual Carousel**, Web Stories, Video Reports, and Breaking News Ticker | **Instant version history & revert** — zero code deployments needed for layout changes | **Audience & Subscribers Inbox** with optional email alert forwarding |

---

## 📸 Visual Showcase

### Public Broadsheet & Reader Experience

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/desktop-home-light.png" alt="Desktop Home Light Mode" />
      <br /><strong>Broadsheet Front Page — Light Mode</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/desktop-home-dark.png" alt="Desktop Home Dark Mode" />
      <br /><strong>Broadsheet Front Page — Dark Mode</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/desktop-article-tts.png" alt="Article Reader with Audio TTS" />
      <br /><strong>Article Reader + Bilingual Audio Narration (TTS)</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/desktop-web-stories.png" alt="Full-Screen Web Stories" />
      <br /><strong>Tap-Through Visual Web Stories</strong>
    </td>
  </tr>
</table>

### Newsroom Admin Panel & Mobile Experience

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/desktop-admin-visual-editor.png" alt="Visual Website Studio" />
      <br /><strong>Shopify/Canva-Style Visual Website Studio</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/desktop-admin-ticker.png" alt="Breaking Ticker & Trending Manager" />
      <br /><strong>Breaking News Ticker & Trending #01–#10 Manager</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/mobile-home.png" alt="Mobile Reader View" />
      <br /><strong>Mobile-First Reader Experience</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/mobile-admin.png" alt="Mobile Admin Desk" />
      <br /><strong>Mobile Newsroom Operations</strong>
    </td>
  </tr>
</table>

---

## ⚡ Platform Capabilities

### 1. Public News Platform
- **All-India & Regional Coverage:** Supports national desks alongside configurable state/district hubs (demonstrated with a 12-district regional module) and bilingual `en` / `hi` / `hinglish` story filtering.
- **Editorial Typography & Accessibility:** Ergonomic `Noto Sans Devanagari` (`400`/`500`/`600` weights—never over-bolded) paired with `Newsreader` serif and reader-controlled font size, line spacing, and reading surface tint.
- **Multimedia Storytelling:** Curved-mask inertial carousel (images + muted looping video clips), tap-through Web Stories, allowlisted Video/Reels hubs, and floating Web Speech API audio narration.
- **Discovery & Syndication:** Instant search, IST date archive, live Weather & AQI widget, RSS (`/rss.xml`), and XML Sitemap (`/sitemap.xml`).

### 2. Newsroom Publishing & CRM Workflows
- **6-Workspace Editorial Shell:** Cleanly organized into *Overview*, *Newsroom*, *Media & Ticker*, *Job Applications*, *Website Editor*, and *Settings & Team*.
- **Full Editorial Lifecycle:** `DRAFT` → `PENDING_REVIEW` → `CHANGES_REQUESTED` / `SCHEDULED` / `PUBLISHED` → `ARCHIVED` with revision history and built-in HI↔EN translation assistance.
- **Recruitment & Team Onboarding:** Candidates apply via `/apply-job` (with magic-byte-validated resume uploads), track progress in `/applicant`, message editors, and get promoted to `JOURNALIST` in one click.

---

## 📊 Implemented vs. Planned Features

| Capability | Current Status | Notes |
| :--- | :---: | :--- |
| Bilingual Broadsheet UI, District Feeds, Search & Archive | ✅ **Live** | English & Hindi Devanagari with Light/Dark themes |
| Visual Website Studio (Draft, Publish, Seat Booking, Revert) | ✅ **Live** | Desktop & Mobile preview canvas |
| 4-Role RBAC, Unified Login & Recruitment Pipeline | ✅ **Live** | `scrypt` password hashing, `HttpOnly` sessions, CSRF guard |
| Curved Visual Carousel, Web Stories, Videos/Reels & TTS Audio | ✅ **Live** | Supports images, muted looping clips & Web Speech API |
| PWA Offline Caching & Subscribers/Signups Inbox | ✅ **Live** | Workbox service worker + optional Resend email alerts |
| Full PostgreSQL Query Engine (All-India Scale) | 🚧 **Planned** | Schema ready (`pg_trgm` + RLS); migrating from hybrid JSON reads |
| Server-Side Image Variant Pipeline (`thumb` / `card` / `hero`) | 🚧 **Planned** | Automated WebP compression & S3/R2 CDN delivery |
| Dynamic SSR Open Graph Cards & `news-sitemap.xml` | 🚧 **Planned** | Per-article social previews & 48h Google News feed |
| Interactive Digital E-Paper Viewer & AI News Assistant | 🚧 **Planned** | Feature-flagged for upcoming national release |

---

## 🏗️ Technology Stack

<div align="center">

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=flat-square&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP_ScrollTrigger-88CE02?style=flat-square&logo=greensock&logoColor=black)

</div>

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router v7, GSAP + ScrollTrigger, Lenis, Embla Carousel, Lucide Icons, Workbox PWA.
- **Backend & Validation:** Node.js, Express, Zod shared schemas, `scrypt` + `timingSafeEqual` auth, magic-byte file upload validation.
- **Database & Cloud Plan:** Hybrid atomic JSON + PostgreSQL (`pgcrypto`, `pg_trgm`, Row-Level Security) with S3-compatible object storage.

---

## 📈 Architecture & All-India Scale

Do Record is architected to evolve from a fast single-node deployment into an **All-India high-volume newsroom platform** supporting **hundreds of daily articles and 100,000+ records annually**:

- **[System Architecture & Database Plan](docs/ARCHITECTURE_AND_DATABASE.md)** — Component topology, PostgreSQL schema, `pg_trgm` bilingual search, and horizontal scaling roadmap.
- **[Features & Product Roadmap](docs/FEATURES_AND_ROADMAP.md)** — Complete breakdown of live capabilities and upcoming national-scale milestones.
- **[Design System & UX Principles](docs/DESIGN_AND_UX.md)** — Editorial color tokens, Devanagari typography rules, and motion accessibility.

---

## 👥 Contributors

| Contributor | Role / GitHub |
| :--- | :--- |
| **Pranav Raj Sahu** | Lead Architect & Founder — [@pranavsahu005](https://github.com/pranavsahu005) |
| **Futures17** | Contributor — [@futures17](https://github.com/futures17) |
| **Aarush** | Contributor — [@aarushxox](https://github.com/aarushxox) |

---

## 🌐 Founder & Ecosystem

Built within the **Hexatom / Aronar AI** product ecosystem by **Pranav Raj Sahu**:

| Category | Links |
| :--- | :--- |
| **Founder Profile** | [Portfolio](https://pranav005-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/pranav-sahu-bb86b8234) · [Devpost](https://devpost.com/pranavsahu005) · [Instagram](https://www.instagram.com/the_future_of_explainer) |
| **Product Ecosystem** | [Hexatom](https://hexatom-org.vercel.app/) · [Aronar AI](https://aronar-ai.vercel.app/) · [Wear Tome](https://weartome.in/) |
| **Inquiries** | `editorial@dorecord.in` · `https://dorecord.in` |

---

## 📄 Copyright & Licensing

**Copyright © 2026 Pranav Raj Sahu · Hexatom Team / Aronar AI. All Rights Reserved.**

This is a proprietary commercial product showcase. No open-source license (including MIT) is granted for the underlying application source code. For commercial licensing or custom All-India newsroom deployments, contact `editorial@dorecord.in`.
