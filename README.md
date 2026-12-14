<div align="center">
  <img src="assets/banners/hero-banner.webp" alt="DoRecord News Platform — Engineered by Hexatom & Aronar AI" width="100%" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Bilingual%20News%20%26%20Visual%20CMS-B91C1C?style=for-the-badge" alt="Bilingual News and Visual CMS" />
  <img src="https://img.shields.io/badge/Languages-English%20%2B%20Hindi%20Devanagari-1D4ED8?style=for-the-badge" alt="English and Hindi Devanagari" />
  <img src="https://img.shields.io/badge/Runtime-Cloudflare%20Workers%20%2B%20D1%20%2B%20ImageKit-0F172A?style=for-the-badge" alt="Cloudflare Workers, D1 and ImageKit" />
  <img src="https://img.shields.io/badge/Showcase-44%20WebP%20Captures%20%2B%2010%20Mermaid%20Diagrams-15803D?style=for-the-badge" alt="44 WebP Captures and 10 Mermaid Diagrams" />
  <img src="https://img.shields.io/badge/Notice-Proprietary%20Product%20Showcase-7F1D1D?style=for-the-badge" alt="Proprietary Product Showcase" />
</p>

<p align="center">
  <a href="#1-product-overview">Overview</a> &bull;
  <a href="#2-product-preview--screenshot-gallery">Preview</a> &bull;
  <a href="#3-platform-capabilities--module-matrix">Capabilities</a> &bull;
  <a href="#4-technical-architecture--mermaid-diagrams">Architecture &amp; Diagrams</a> &bull;
  <a href="#5-conceptual-d1-relational-data-model">Data Model</a> &bull;
  <a href="#6-repository-structure--documentation-map">Structure &amp; Docs</a> &bull;
  <a href="#9-technology-stack">Tech Stack</a> &bull;
  <a href="#10-quality-assurance--testing">QA</a> &bull;
  <a href="#13-development-credits--ecosystem-attribution">Credits</a>
</p>

> **Public Showcase Notice:** This repository presents official product documentation, conceptual architecture diagrams, and sanitised demonstration visuals for the **DoRecord News Platform**, engineered by **Hexatom** and **Aronar AI**. Underlying application source code, private APIs, database schemas, credentials, and client data are strictly excluded. See [NOTICE.md](NOTICE.md).

---

## 1. Product Overview

**DoRecord** is a production-deployed, bilingual (**English and Hindi Devanagari**) Digital News Publishing Platform and Administrative CMS engineered to give newsrooms full editorial and visual independence without relying on developers for routine publishing or website updates.

Built as a unified cloud software system rather than a static website, DoRecord combines a fast broadsheet reader website, a multi-workspace mobile-ready Administrative CMS, synchronized visual layout editors (**Visual Studio**, **Placement Room**, and **Web Wireframe**), database-driven page editing, newsroom recruitment workflows, an automated 18-folder ImageKit CDN pipeline, and persistent Cloudflare D1 storage.

### Visual Identity &amp; Design Tokens

| Role | Token | Hex | Usage |
| :--- | :--- | :---: | :--- |
| **Editorial Paper Canvas** | Warm Newsprint | `#FAF9F6` | Primary light-mode reading surface across broadsheet and article views |
| **Secondary Surface** | Soft Stone | `#F4F1EA` | Editorial cards, district chips, inspector panels, and metadata strips |
| **Dark Mode Surface** | Deep Slate | `#14161B` | Adaptive dark-mode background preserving editorial contrast |
| **Masthead Ink** | Charcoal Ink | `#141413` | Primary headlines, navigation labels, and high-contrast broadsheet typography |
| **Editorial Accent** | DoRecord Crimson | `#B91C1C` | Breaking news wire, active badges, category highlights, and primary CTAs |
| **Hairline Divider** | Stone Border | `#E7E5E4` | Broadsheet column rules, card borders, and section dividers |

### Project Mind Map

```mermaid
mindmap
  root((DoRecord News Platform))
    Public Broadsheet Website
      English & Hindi Devanagari Editions
      Breaking Ticker & Trending Carousel
      3D Curved Visual Dispatches
      District & Category Regional Hubs
      Article Reader, TTS Audio & Ratings
      Web Stories, Blogs & Video Reels
      About Us, Masthead & Careers Portal
      PWA Install & Adaptive Light/Dark Theme
    Administrative CMS
      Dashboard, KPIs & IST Calendar
      Article Composer & Clean Formatter
      Bulk Multi-Article Upload Workspace
      Synchronized Website Editor
        Visual Studio Live Canvas
        Placement Room Slot Controls
        Web Wireframe Box Map
      D1-Backed Website Pages CMS
      Ticker, Visual Carousel & Web Stories
      18-Folder ImageKit Media Library
      Recruitment & Applicant Tracking
      Audience CRM, RBAC & Backup Export
    Cloud Edge & Data
      Cloudflare Workers Edge Runtime
      Cloudflare D1 Relational SQLite
      ImageKit CDN & Corner Watermarks
      Server-Enforced Sessions & CSRF
    Engineering & Delivery
      56/56 Shared Unit Tests
      Worker + D1 Integration Suite
      Playwright Chromium QA
      Hexatom & Aronar AI Delivery
```

---

## 2. Product Preview &amp; Screenshot Gallery

> **Complete Visual Showcase:** View all **44 optimised WebP captures** (13 Desktop, 4 Mobile, and 27 Sanitised Admin CMS modules) in [**`docs/SCREENSHOT_GALLERY.md`**](docs/SCREENSHOT_GALLERY.md).

### 2.1 Full-Page Production Homepage Preview

<details>
  <summary><strong>Expand Full-Page Desktop Broadsheet Capture (1270 &times; 6420 px, optimised WebP)</strong></summary>
  <br />
  <p align="center">
    <img src="assets/screenshots/desktop/full-preview.webp" alt="DoRecord Full-Page Homepage Preview" width="760" />
  </p>
</details>

### 2.2 Public Broadsheet &amp; Reader Experience

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/home-light.webp" alt="DoRecord Desktop Home Light Mode" width="100%" /><br />
      <sub><strong>Broadsheet Home (Light):</strong> Masthead, breaking wire, hero lead, and regional grid</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/home-dark.webp" alt="DoRecord Desktop Home Dark Mode" width="100%" /><br />
      <sub><strong>Broadsheet Home (Dark):</strong> Adaptive dark palette with full editorial contrast</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/hindi-edition.webp" alt="DoRecord Hindi Devanagari Edition" width="100%" /><br />
      <sub><strong>Hindi Devanagari Edition:</strong> Bilingual switching across headlines, nav, and feeds</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/article-reader.webp" alt="DoRecord Article Reader View" width="100%" /><br />
      <sub><strong>Article Reader:</strong> Structured blocks, TTS audio narration, ratings, and related news</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/web-stories.webp" alt="DoRecord Web Stories" width="100%" /><br />
      <sub><strong>Visual Web Stories:</strong> Tap-through vertical editorial story decks</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/desktop/district-hub.webp" alt="DoRecord District Hub" width="100%" /><br />
      <sub><strong>Regional District Hub:</strong> Localised bureau reporting and topic navigation</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshots/mobile/mobile-home.webp" alt="Mobile Home Light" width="210" />
  <img src="assets/screenshots/mobile/mobile-dark.webp" alt="Mobile Home Dark" width="210" />
  <img src="assets/screenshots/mobile/mobile-article.webp" alt="Mobile Article Reader" width="210" />
  <img src="assets/screenshots/mobile/mobile-webstories.webp" alt="Mobile Web Stories" width="210" />
</p>

### 2.3 Administrative CMS &amp; Synchronized Visual Editors (Sanitised Demo)

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/admin-demo/admin-dashboard.webp" alt="Admin Dashboard" width="100%" /><br />
      <sub><strong>Dashboard &amp; Live Stats:</strong> Editorial KPIs, queue status, and quick actions</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/admin-demo/admin-visual-studio.webp" alt="Visual Studio Editor" width="100%" /><br />
      <sub><strong>Visual Studio:</strong> Content-aware live preview synchronized with draft layout</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/admin-demo/admin-wireframe-editor.webp" alt="Web Wireframe Editor" width="100%" /><br />
      <sub><strong>Web Wireframe:</strong> Numbered section/box map with inline replace and device modes</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/admin-demo/admin-composer.webp" alt="Article Composer" width="100%" /><br />
      <sub><strong>Article Composer:</strong> Bilingual fields, structured blocks, and ImageKit uploader</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/admin-demo/admin-quick-upload.webp" alt="Bulk News Upload" width="100%" /><br />
      <sub><strong>Bulk News Upload:</strong> Multi-article queue with deterministic Clean &amp; Format utility</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/admin-demo/admin-media-library.webp" alt="Media Library" width="100%" /><br />
      <sub><strong>Media Library:</strong> 18-category ImageKit inventory with usage filters and previews</sub>
    </td>
  </tr>
</table>

<p align="center">
  <strong>Explore all 27 Admin CMS &amp; 17 Public screenshots:</strong> <a href="docs/SCREENSHOT_GALLERY.md"><strong>Open Complete Screenshot Gallery (<code>docs/SCREENSHOT_GALLERY.md</code>)</strong></a>
</p>

---

## 3. Platform Capabilities &amp; Module Matrix

### 3.1 Public News &amp; Reader Modules

| Module | Key Capabilities | Reference |
| :--- | :--- | :--- |
| **Broadsheet Front Page** | Asymmetric hero lead, Desk Dispatches, Rapid Wire, Top Picks, Today's Headlines, Trending Now, and regional strips | [`docs/FEATURES.md`](docs/FEATURES.md) |
| **Bilingual EN / HI Engine** | Instant switching between English and Hindi Devanagari across navigation, headings, and translated dispatches | [`docs/PRODUCT_OVERVIEW.md`](docs/PRODUCT_OVERVIEW.md) |
| **Carousels &amp; Motion** | Lenis smooth scroll + GSAP reveals + decoupled Embla carousels (Breaking Ticker, Trending, 3D Visual Dispatches) | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) |
| **Article Reader &amp; Audio** | Clean editorial reading, Web Speech TTS audio narration, reader ratings, bookmarks, and related news | [`docs/FEATURES.md`](docs/FEATURES.md) |
| **Web Stories, Blogs &amp; Videos** | Tap-through visual story decks, long-form editorial columns, photo gallery, and video reels | [`docs/FEATURES.md`](docs/FEATURES.md) |
| **About, Pages &amp; Careers** | D1-managed About Us, Contact, Policy pages, public team directory, and job application portal | [`docs/FEATURES.md`](docs/FEATURES.md) |

### 3.2 Administrative CMS Modules

| Workspace | Modules &amp; Operational Controls | Showcase Visuals |
| :--- | :--- | :--- |
| **Overview** | Live KPI Dashboard, IST Editorial Calendar, Multi-Day Story Reuse | [`SCREENSHOT_GALLERY.md`](docs/SCREENSHOT_GALLERY.md#41-overview-calendar--publishing-desks) |
| **Newsroom** | All Stories, Drafts Queue, Article Composer, Clean &amp; Format News, Bulk Upload, Archive, Recycle Bin | [`SCREENSHOT_GALLERY.md`](docs/SCREENSHOT_GALLERY.md#41-overview-calendar--publishing-desks) |
| **Website Editor** | Visual Studio, Placement Room, Web Wireframe (synced draft state), Website Pages CMS, Regional Nav | [`SCREENSHOT_GALLERY.md`](docs/SCREENSHOT_GALLERY.md#42-website-editor-wireframe--placement-controls) |
| **Media &amp; Formats** | 18-Folder ImageKit Media Library, Breaking Ticker, Curved Visual Carousel, Web Stories, Blogs, Videos | [`SCREENSHOT_GALLERY.md`](docs/SCREENSHOT_GALLERY.md#43-breaking-ticker-visual-carousel-stories--multimedia) |
| **People &amp; Audience** | Recruitment &amp; Applicant Pipeline, Public Team Directory, Reader Opinions, Audience CRM, Newsletter | [`SCREENSHOT_GALLERY.md`](docs/SCREENSHOT_GALLERY.md#44-taxonomy-recruitment-audience-security--guidance) |
| **Governance &amp; Help** | Staff RBAC (`SUPER_ADMIN`, `MANAGER`, `EDITOR`, `JOURNALIST`), Site Settings, Backup Export, Guided Tour | [`SCREENSHOT_GALLERY.md`](docs/SCREENSHOT_GALLERY.md#44-taxonomy-recruitment-audience-security--guidance) |

---

## 4. Technical Architecture &amp; Mermaid Diagrams

### 4.1 Complete System Architecture

<div align="center">
  <img src="assets/diagrams/system-architecture.webp" alt="DoRecord Complete System Architecture" width="100%" />
</div>

```mermaid
flowchart TD
    subgraph Clients["Client Layer (Desktop & Mobile Browsers / PWA)"]
        PUB["Public Broadsheet Reader (React 19 + Tailwind + GSAP/Lenis)"]
        CMS["Administrative CMS (26 Tabs + 3 Synced Layout Editors)"]
    end

    subgraph Edge["Cloudflare Workers Edge Layer"]
        SSR["HTML & SEO Meta Injector (OG / Twitter / Canonical)"]
        API["REST API Router (Auth, CSRF, Validation, Rate Limiting)"]
        CRON["Scheduled Maintenance & Cleanup Jobs"]
    end

    subgraph Data["Persistent Storage & Media CDN"]
        D1["Cloudflare D1 (Relational SQLite: Content, Drafts, RBAC, Audit)"]
        IK["ImageKit Media Infrastructure (18 Canonical Folders + Watermarks)"]
    end

    PUB --> SSR
    PUB --> API
    CMS --> API
    API --> D1
    API --> IK
    CRON --> D1
    IK -->|WebP + Responsive Srcset CDN| PUB
    IK -->|Thumbnails & Picker Inventory| CMS
```

### 4.2 Administrative CMS Module Map

```mermaid
flowchart TD
    ADMIN["Admin Shell (RBAC-Gated Workspace)"] --> OV["Overview: Dashboard & IST Calendar"]
    ADMIN --> NR["Newsroom: Stories, Drafts, Composer, Bulk Upload"]
    ADMIN --> ED["Website Editor: Visual Studio / Placement Room / Web Wireframe"]
    ADMIN --> PG["Website Pages CMS: About, Contact, Policy, Banners"]
    ADMIN --> MD["Media & Formats: 18-Folder ImageKit, Carousel, Web Stories, Blogs, Videos"]
    ADMIN --> TX["Taxonomy: Categories & Regional District Navigation"]
    ADMIN --> HR["Hiring & Team: Job Posts, Applicant Pipeline, Public Team"]
    ADMIN --> AU["Audience & Ops: Opinions, Subscribers, Staff RBAC, Backup, Guided Tour"]
```

### 4.3 Frontend and Backend Communication Flow

```mermaid
sequenceDiagram
    actor Reader as Reader / Editor
    participant UI as React SPA (Edge-Served)
    participant Worker as Cloudflare Worker API
    participant D1 as Cloudflare D1 (SQLite)
    participant IK as ImageKit CDN

    Reader->>UI: Open Public Homepage / Article
    UI->>Worker: GET public content & published layout
    Worker->>D1: Query published articles, layout_state & taxonomy
    D1-->>Worker: Normalized editorial records
    Worker-->>UI: JSON payload + cache headers
    UI->>IK: Fetch WebP image with corner watermark transform
    IK-->>UI: Optimised CDN image delivery

    Reader->>UI: Editor saves Draft Layout / Article
    UI->>Worker: Authenticated mutation + CSRF token
    Worker->>D1: Persist draft state & audit_log entry
    D1-->>Worker: Confirmed revision
    Worker-->>UI: Updated state (live site unaffected until Publish)
```

### 4.4 Editorial Publishing Lifecycle

<div align="center">
  <img src="assets/diagrams/editorial-workflow.webp" alt="DoRecord Editorial Publishing Workflow" width="100%" />
</div>

```mermaid
flowchart LR
    DRAFT["Author / Bulk Import / Clean & Format"] --> REVIEW["Drafts Queue & Bilingual Check"]
    REVIEW --> LAYOUT["Assign in Visual Studio / Placement / Wireframe"]
    LAYOUT --> SAVE["Save Isolated Draft Layout"]
    SAVE --> PUB["Explicit Publish Action"]
    PUB --> LIVE["D1 Live State + SEO Meta + Public Broadsheet"]
    LIVE --> ARCH["60-Day Archive / Recycle Bin"]
```

### 4.5 ImageKit Media Management Pipeline

<div align="center">
  <img src="assets/diagrams/media-pipeline.webp" alt="DoRecord ImageKit Media Infrastructure" width="100%" />
</div>

```mermaid
flowchart LR
    UP["CMS Image Control (Upload / Picker / URL)"] --> VAL["Server Validation (MIME, Size, Auth)"]
    VAL --> ROUTE["Route to 1 of 18 Canonical ImageKit Folders"]
    ROUTE --> STORE["ImageKit Origin + D1 Media Record"]
    STORE --> TRANS["Responsive Widths + WebP Compression"]
    TRANS --> WM["Editorial Bottom-Right Transparent Watermark (7-9%)"]
    WM --> CDN["Global ImageKit CDN Delivery"]
```

### 4.6 Authentication and Role Management Flow

```mermaid
flowchart TD
    REQ["Request to /admin or Protected API"] --> COOKIE{"Valid HttpOnly Session Cookie?"}
    COOKIE -- No --> LOGIN["Redirect to /login (Validated Return Path)"]
    LOGIN --> CRED["Salted Password Hash Verification / Recovery Code"]
    CRED --> ISSUE["Issue Session Token + CSRF Context"]
    ISSUE --> RBAC
    COOKIE -- Yes --> RBAC{"Server-Side Role Check"}
    RBAC -- SUPER_ADMIN --> FULL["Full Platform, RBAC, Settings & Backup Access"]
    RBAC -- MANAGER / EDITOR --> DESK["Editorial Desk, Layout Studio, Pages & Hiring"]
    RBAC -- JOURNALIST --> WRITER["Story Composer, Drafts & Own Submissions"]
    RBAC -- Reader / Applicant --> PORTAL["Reader Bookmarks / Job Application Portal Only"]
```

---

## 5. Conceptual D1 Relational Data Model

The diagram below illustrates DoRecord's **Cloudflare D1** relational architecture at a safe conceptual level (key domain entities and foreign-key relationships, omitting private SQL definitions, sensitive credential columns, and production records).

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : "authenticates"
    USERS ||--o{ ARTICLES : "authors"
    CATEGORIES ||--o{ ARTICLES : "classifies"
    ARTICLES ||--o{ ARTICLE_TRANSLATIONS : "localises_en_hi"
    ARTICLES ||--o{ ARTICLE_REVISIONS : "versions"
    ARTICLES ||--o{ ARTICLE_MEDIA : "attaches"
    MEDIA ||--o{ ARTICLE_MEDIA : "referenced_in"
    ARTICLES ||--o{ TRENDING_SLOTS : "featured_in"
    ARTICLES ||--o{ READER_BOOKMARKS : "saved_by"
    READER_ACCOUNTS ||--o{ READER_BOOKMARKS : "owns"
    LAYOUT_STATE ||--o{ LAYOUT_VERSIONS : "snapshots"
    SITE_PAGES ||--o{ SITE_PAGE_REVISIONS : "tracks_drafts"
    JOB_POSTS ||--o{ JOB_APPLICATIONS : "receives"
    APPLICANT_ACCOUNTS ||--o{ JOB_APPLICATIONS : "submits"

    USERS {
        string id PK
        string role
        boolean is_active
    }
    ARTICLES {
        string id PK
        string slug
        string status
        string category_id FK
        string author_id FK
        string region_slug
    }
    ARTICLE_TRANSLATIONS {
        string id PK
        string article_id FK
        string language
        string headline
    }
    CATEGORIES {
        string id PK
        string slug
        string name_en
        string name_hi
    }
    REGIONS {
        string id PK
        string slug
        string name_en
        boolean is_visible
    }
    MEDIA {
        string id PK
        string folder
        string status
        int width
        int height
    }
    LAYOUT_STATE {
        string id PK
        string mode
        string status
    }
    SITE_PAGES {
        string id PK
        string slug
        string status
    }
    WEB_STORIES {
        string id PK
        string slug
        string status
    }
    JOB_POSTS {
        string id PK
        string slug
        string status
    }
    JOB_APPLICATIONS {
        string id PK
        string job_post_id FK
        string applicant_account_id FK
        string status
    }
    READER_ACCOUNTS {
        string id PK
        string preferred_language
        string home_district
    }
```

---

## 6. Repository Structure &amp; Documentation Map

### 6.1 Public Showcase Directory Tree

```text
do-record-news-platform/
├── README.md                                  # Master technical showcase, diagrams & attribution
├── NOTICE.md                                  # Proprietary software notice & intellectual property terms
├── assets/
│   ├── banners/                               # Hero banner, social preview & composite showcase pairs (5 WebPs)
│   ├── branding/                              # DoRecord, Hexatom, Aronar AI & dark/light lockup strip (4 WebPs)
│   ├── diagrams/                              # Rendered WebP architecture, editorial, media & engineering diagrams (4 WebPs)
│   ├── infographics/                          # Production infrastructure & responsive ecosystem infographics (2 WebPs)
│   ├── screenshots/
│   │   ├── desktop/                           # Full-page capture + 12 desktop public product views (13 WebPs)
│   │   ├── mobile/                            # Mobile light, dark, article & web stories captures (4 WebPs)
│   │   └── admin-demo/                        # Sanitised Administrative CMS module captures (27 WebPs)
│   └── technology/                            # Verified SVG icons for stack, engineering tools & channels (34 SVGs)
└── docs/
    ├── SCREENSHOT_GALLERY.md                  # Complete 44-capture visual gallery (Desktop, Mobile, Admin CMS)
    ├── PRODUCT_OVERVIEW.md                    # Product positioning, bilingual broadsheet & CMS overview
    ├── FEATURES.md                            # Complete public & administrative module inventory
    ├── ARCHITECTURE.md                        # System topology, Cloudflare Workers, D1 & motion runtime
    ├── EDITORIAL_WORKFLOW.md                  # Authoring, Clean & Format utility, bulk upload & publishing
    ├── MEDIA_INFRASTRUCTURE.md                # 18-folder ImageKit architecture & transparent corner watermark
    ├── TECHNOLOGY_STACK.md                    # Production dependencies vs. engineering & AI development tools
    ├── ENGINEERING_WORKFLOW.md                # Requirements, design, engineering, QA & deployment lifecycle
    ├── QUALITY_ASSURANCE.md                   # Unit tests, D1 integration checks, browser QA & boundaries
    ├── SECURITY_OVERVIEW.md                   # RBAC, session hardening, CSRF & secret isolation
    └── COMMERCIAL_AVAILABILITY.md             # Custom platform engineering & commercial engagement scope
```

### 6.2 Clickable Documentation Map

| Document | Contents &amp; Scope |
| :--- | :--- |
| [`README.md`](README.md) | Master showcase overview, design tokens, 10 Mermaid diagrams, D1 entity model, tech stack, QA &amp; credits |
| [`NOTICE.md`](NOTICE.md) | Proprietary software copyright notice and public showcase boundaries |
| [`docs/SCREENSHOT_GALLERY.md`](docs/SCREENSHOT_GALLERY.md) | Complete 44-capture WebP gallery across Desktop, Mobile, and 27 sanitised Admin CMS views |
| [`docs/PRODUCT_OVERVIEW.md`](docs/PRODUCT_OVERVIEW.md) | Newsroom platform scope, bilingual broadsheet reader experience, and CMS value proposition |
| [`docs/FEATURES.md`](docs/FEATURES.md) | Detailed capability breakdown across public reading, editorial tools, and administration |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Cloudflare Workers edge runtime, D1 persistence, SEO metadata injection, and GSAP/Lenis motion |
| [`docs/EDITORIAL_WORKFLOW.md`](docs/EDITORIAL_WORKFLOW.md) | Drafting, deterministic Clean &amp; Format News cleaner, bulk import, and draft-isolated publishing |
| [`docs/MEDIA_INFRASTRUCTURE.md`](docs/MEDIA_INFRASTRUCTURE.md) | Centralized ImageKit media service, 18 canonical folders, WebP delivery, and 7–9% corner watermark |
| [`docs/TECHNOLOGY_STACK.md`](docs/TECHNOLOGY_STACK.md) | Full separation of production runtime libraries and engineering/AI assistance tools |
| [`docs/ENGINEERING_WORKFLOW.md`](docs/ENGINEERING_WORKFLOW.md) | End-to-end engineering, verification, and release workflow |
| [`docs/QUALITY_ASSURANCE.md`](docs/QUALITY_ASSURANCE.md) | Verified test counts, browser audit scope, console verification, and pending physical-device sign-off |
| [`docs/SECURITY_OVERVIEW.md`](docs/SECURITY_OVERVIEW.md) | Authentication, salted hashing, CSRF, return-path validation, and secret isolation |
| [`docs/COMMERCIAL_AVAILABILITY.md`](docs/COMMERCIAL_AVAILABILITY.md) | Custom editorial CMS and news platform development engagements by Hexatom &amp; Aronar AI |

---

## 7. Responsive &amp; Motion Ecosystem

<div align="center">
  <img src="assets/infographics/responsive-ecosystem.webp" alt="DoRecord Responsive Desktop, Mobile and Admin Ecosystem" width="100%" />
</div>

- **Desktop, Tablet &amp; Mobile Parity:** Asymmetric broadsheet grids adapt into touch-friendly mobile cards (`390px`+ verified with zero horizontal overflow), paired with bottom quick-access navigation and responsive admin drawers.
- **Motion &amp; Touch Safety:** Public smooth scrolling (`Lenis`) and GSAP reveals run on a unified animation clock while keeping mobile touch scrolling natural, respecting `prefers-reduced-motion` preferences, decoupling Embla carousels from Lenis, and keeping Admin CMS editors scroll-native.

---

## 8. Engineering Team &amp; Testing Lifecycle

<div align="center">
  <img src="assets/diagrams/engineering-workflow.webp" alt="Engineering and AI-Assisted Development Lifecycle" width="100%" />
</div>

### 8.1 Engineering Team Workflow

```mermaid
flowchart LR
    REQ["Newsroom & Client Requirements"] --> DES["Editorial UX & Wireframe Design"]
    DES --> ENG["Frontend + Worker + D1 Engineering"]
    ENG --> REV["AI-Assisted Code & Security Review"]
    REV --> QA["Automated Unit, D1 & Chromium QA"]
    QA --> REL["Cloudflare Workers & D1 Release"]
```

### 8.2 Testing and Deployment Lifecycle

```mermaid
flowchart LR
    UNIT["56/56 Shared Unit Tests"] --> TS["Frontend & Worker TypeScript (0 Errors)"]
    TS --> INT["Worker + D1 Integration Suite"]
    INT --> BUILD["Vite Production Bundle + PWA Manifest"]
    BUILD --> EDGE["Cloudflare Workers + Remote D1 Migration"]
    EDGE --> BROWSER["Headless Chromium Desktop & Mobile Audit"]
    BROWSER --> UAT["Physical-Device Owner Acceptance (Pending)"]
```

---

## 9. Technology Stack

### Production Runtime &amp; Cloud Infrastructure

<table>
  <tr>
    <td align="center" width="110"><img src="assets/technology/react.svg" width="32" alt="React" /><br /><strong>React 19</strong></td>
    <td align="center" width="110"><img src="assets/technology/typescript.svg" width="32" alt="TypeScript" /><br /><strong>TypeScript</strong></td>
    <td align="center" width="110"><img src="assets/technology/javascript.svg" width="32" alt="JavaScript" /><br /><strong>JavaScript</strong></td>
    <td align="center" width="110"><img src="assets/technology/vite.svg" width="32" alt="Vite" /><br /><strong>Vite</strong></td>
    <td align="center" width="110"><img src="assets/technology/tailwindcss.svg" width="32" alt="Tailwind CSS" /><br /><strong>Tailwind CSS</strong></td>
    <td align="center" width="110"><img src="assets/technology/gsap.svg" width="32" alt="GSAP" /><br /><strong>GSAP</strong></td>
  </tr>
  <tr>
    <td align="center" width="110"><img src="assets/technology/cloudflare-workers.svg" width="32" alt="Cloudflare Workers" /><br /><strong>Workers</strong></td>
    <td align="center" width="110"><img src="assets/technology/cloudflare-d1.svg" width="32" alt="Cloudflare D1" /><br /><strong>Cloudflare D1</strong></td>
    <td align="center" width="110"><img src="assets/technology/imagekit.svg" width="32" alt="ImageKit" /><br /><strong>ImageKit</strong></td>
    <td align="center" width="110"><img src="assets/technology/cloudflare.svg" width="32" alt="Cloudflare CDN" /><br /><strong>Cloudflare CDN</strong></td>
    <td align="center" width="110"><img src="assets/technology/nodejs.svg" width="32" alt="Node.js" /><br /><strong>Node.js</strong></td>
    <td align="center" width="110"><img src="assets/technology/html5.svg" width="32" alt="HTML5 &amp; PWA" /><br /><strong>HTML5 / PWA</strong></td>
  </tr>
</table>

### Engineering, Testing &amp; AI Development Tools

<table>
  <tr>
    <td align="center" width="110"><img src="assets/technology/git.svg" width="32" alt="Git" /><br /><strong>Git</strong></td>
    <td align="center" width="110"><img src="assets/technology/github.svg" width="32" alt="GitHub" /><br /><strong>GitHub</strong></td>
    <td align="center" width="110"><img src="assets/technology/vscode.svg" width="32" alt="VS Code" /><br /><strong>VS Code</strong></td>
    <td align="center" width="110"><img src="assets/technology/playwright.svg" width="32" alt="Playwright" /><br /><strong>Playwright</strong></td>
    <td align="center" width="110"><img src="assets/technology/opencode.svg" width="32" alt="OpenCode" /><br /><strong>OpenCode</strong></td>
    <td align="center" width="110"><img src="assets/technology/google-antigravity.svg" width="32" alt="Google Antigravity Pro" /><br /><strong>Antigravity Pro</strong></td>
  </tr>
  <tr>
    <td align="center" width="110"><img src="assets/technology/google-ai-studio.svg" width="32" alt="Google AI Studio" /><br /><strong>AI Studio</strong></td>
    <td align="center" width="110"><img src="assets/technology/gemini.svg" width="32" alt="Gemini Pro" /><br /><strong>Gemini Pro</strong></td>
    <td align="center" width="110"><img src="assets/technology/claude.svg" width="32" alt="Claude" /><br /><strong>Claude</strong></td>
    <td align="center" width="110"><img src="assets/technology/chatgpt.svg" width="32" alt="ChatGPT" /><br /><strong>ChatGPT</strong></td>
    <td align="center" width="110"><img src="assets/technology/gpt-astra.svg" width="32" alt="GPT Astra Pro" /><br /><strong>GPT Astra Pro</strong></td>
    <td align="center" width="110"><img src="assets/technology/base44.svg" width="32" alt="Base44" /><br /><strong>Base44 (UX Ref)</strong></td>
  </tr>
</table>

Full stack details &amp; Design/UX methods: [Technology Stack (`docs/TECHNOLOGY_STACK.md`)](docs/TECHNOLOGY_STACK.md)

---

## 10. Quality Assurance &amp; Testing

| Verification Check | Verified Result | Notes |
| :--- | :---: | :--- |
| **Shared Unit Test Suite** | **56 / 56 Passed** | Domain layout rules, cleaner/formatter, folder routing, watermarks, motion guards |
| **Frontend &amp; Worker TypeScript** | **Passed (0 Errors)** | Clean compilation across frontend and Cloudflare Worker targets |
| **Worker + D1 Integration Suite** | **Passed** | End-to-end APIs, draft isolation, media lifecycle, RBAC, and recovery flows |
| **ImageKit Folder &amp; Watermark Audit** | **Completed** | 18 canonical media categories structured; transparent corner watermark verified |
| **Live Production Console &amp; Article Audit** | **0 App Errors** | Clean Chrome verification on live homepage &amp; article routes (`0` pageerrors, `0` HTTP &ge; 400); `beforeinstallprompt` log is normal deferred PWA behavior; `content.js` notice originates from browser extensions |
| **Automated Desktop &amp; Mobile Browser QA** | **Passed (Chromium)** | Responsive Light/Dark rendering, zero horizontal overflow, clean public routes |
| **Physical-Device Owner Acceptance** | **Pending** | Real-device client verification on physical Windows PC and mobile phones remains pending |

Details: [Quality Assurance &amp; Testing (`docs/QUALITY_ASSURANCE.md`)](docs/QUALITY_ASSURANCE.md)

---

## 11. Cloud Deployment Infrastructure

<div align="center">
  <img src="assets/infographics/production-infrastructure.webp" alt="Cloudflare Workers, D1 and ImageKit Production Infrastructure" width="100%" />
</div>

Serverless Cloudflare Workers serve compiled static assets alongside edge REST endpoints, server-rendered SEO metadata, and scheduled maintenance jobs backed by Cloudflare D1 and ImageKit CDN.

---

## 12. Product Use Cases

- Digital News Organisations &amp; Independent Online Publishers
- Bilingual / Regional District News Networks
- Editorial Teams Requiring Structured Review &amp; Bulk Imports
- Media Businesses, Digital Magazines &amp; Visual Web Story Outlets
- Content-Driven Organisations Seeking Custom Visual Wireframe CMS Builds

---

## 13. Development Credits &amp; Ecosystem Attribution

### Project Contributors

| Contributor | GitHub | Responsibility |
| :--- | :--- | :--- |
| **Pranav Raj Sahu** | <img src="assets/technology/github.svg" width="15" alt="" /> [pranavsahu005](https://github.com/pranavsahu005) | Founder &amp; Project Lead |
| **Saif Alam** | <img src="assets/technology/github.svg" width="15" alt="" /> [Saif7033](https://github.com/Saif7033) | Backend Development &amp; Project Coordination |

### Ecosystem Contributors &amp; References

*The accounts below belong to the broader Hexatom &amp; Aronar AI ecosystem and are credited as ecosystem references rather than direct DoRecord codebase contributors:*

| Ecosystem Account | Reference |
| :--- | :--- |
| **Futures17** | <img src="assets/technology/github.svg" width="15" alt="" /> [Futures17](https://github.com/futures17) |
| **Aarush** | <img src="assets/technology/github.svg" width="15" alt="" /> [Aarush](https://github.com/aarushxox) |
| **Wear Tome** | <img src="assets/technology/github.svg" width="15" alt="" /> [Wear Tome](https://github.com/weartome) |

### Founder Connect &mdash; Pranav Raj Sahu

| Channel | Official Link |
| :--- | :--- |
| <img src="assets/technology/github.svg" width="16" alt="" /> **GitHub** | [pranavsahu005](https://github.com/pranavsahu005) |
| <img src="assets/technology/globe.svg" width="16" alt="" /> **Portfolio** | [Pranav Sahu Portfolio](https://pranav005-portfolio.netlify.app/) |
| <img src="assets/technology/cloudflare.svg" width="16" alt="" /> **Hexatom Showcase** | [Hexatom Portfolio](https://hexatom.imaginefuture1-7.workers.dev/) |
| <img src="assets/technology/linkedin.svg" width="16" alt="" /> **LinkedIn** | [Pranav Sahu](https://www.linkedin.com/in/pranav-sahu-bb86b8234) |
| <img src="assets/technology/devpost.svg" width="16" alt="" /> **Devpost** | [pranavsahu005](https://devpost.com/pranavsahu005) |
| <img src="assets/technology/instagram.svg" width="16" alt="" /> **Instagram** | [@the_future_of_explainer](https://www.instagram.com/the_future_of_explainer) |
| <img src="assets/technology/facebook.svg" width="16" alt="" /> **Facebook** | [Pranav Sahu](https://www.facebook.com/profile.php?id=100078424104712) |

### Wear Tome &mdash; Official Channels

| Channel | Official Link |
| :--- | :--- |
| <img src="assets/technology/globe.svg" width="16" alt="" /> **Website** | [weartome.in](https://weartome.in/) |
| <img src="assets/technology/github.svg" width="16" alt="" /> **GitHub** | [weartome](https://github.com/weartome) |
| <img src="assets/technology/instagram.svg" width="16" alt="" /> **Instagram** | [@wear_tome](https://www.instagram.com/wear_tome) |
| <img src="assets/technology/facebook.svg" width="16" alt="" /> **Facebook** | [Wear Tome](https://www.facebook.com/profile.php?id=100091375722751) |
| <img src="assets/technology/pinterest.svg" width="16" alt="" /> **Pinterest** | [Wear Tome](https://in.pinterest.com/weartome) |

### Engineered &amp; Curated by Pranav Raj Sahu &mdash; Hexatom Team / Aronar AI

| Platform / Project | Official Link | Category |
| :--- | :--- | :--- |
| <img src="assets/technology/globe.svg" width="15" alt="" /> **Hexatom** | [Website](https://hexatom-org.vercel.app/) | Technology Agency |
| <img src="assets/technology/cloudflare.svg" width="15" alt="" /> **Hexatom Portfolio** | [Showcase](https://hexatom.imaginefuture1-7.workers.dev/) | Engineering Portfolio |
| <img src="assets/technology/google-ai-studio.svg" width="15" alt="" /> **Aronar AI** | [Website](https://aronar-ai.vercel.app/) | AI Venture |
| <img src="assets/technology/globe.svg" width="15" alt="" /> **Wear Tome** | [Website](https://weartome.in/) | Streetwear Brand |
| <img src="assets/technology/linkedin.svg" width="15" alt="" /> **Pranav Sahu Portfolio** | [Portfolio](https://pranav005-portfolio.netlify.app/) | Founder |
| <img src="assets/technology/cloudflare-workers.svg" width="15" alt="" /> **Hexatom Fonts** | [Typography](https://the-fonts-hexatom.pranavsahu005.workers.dev/) | Typography Tool |
| <img src="assets/technology/base44.svg" width="15" alt="" /> **Hexatom Colors** | [Colors](https://hexatom-the-colors.base44.app/) | Colour System Tool |
| <img src="assets/technology/base44.svg" width="15" alt="" /> **CREVR Media Flow** | [Media Flow](https://crevr-media-flow.base44.app/) | CREVR Tool |
| <img src="assets/technology/globe.svg" width="15" alt="" /> **CREVR Studio App** | [Studio](https://crevr-807931817037.asia-southeast1.run.app/) | CREVR Tool |
| <img src="assets/technology/globe.svg" width="15" alt="" /> **CREVR Tree** | [CREVR Tree](https://crevr-tree.vercel.app/) | CREVR Links |

---

## 14. Commercial Availability &amp; Contact

Custom digital news platforms, bilingual editorial CMS suites, visual wireframe editors, and cloud media pipelines developed by **Hexatom** and **Aronar AI** are available for tailored commercial engagements scoped per organisation.

- **Commercial Scope:** [Commercial Availability (`docs/COMMERCIAL_AVAILABILITY.md`)](docs/COMMERCIAL_AVAILABILITY.md)
- **Engineering Partners:** [Hexatom](https://hexatom-org.vercel.app/) &bull; [Aronar AI](https://aronar-ai.vercel.app/)
- **Founder &amp; Project Lead:** [Pranav Raj Sahu (Portfolio)](https://pranav005-portfolio.netlify.app/) &bull; [LinkedIn](https://www.linkedin.com/in/pranav-sahu-bb86b8234) &bull; [Instagram](https://www.instagram.com/the_future_of_explainer)
- **Public Product Reference:** `https://dorecord.in` &bull; `editorial@dorecord.in`

---

## 15. Proprietary Software Notice

**Copyright &copy; 2026 Pranav Raj Sahu &middot; Hexatom Team / Aronar AI. All Rights Reserved.**

> **This repository contains product documentation and demonstration assets only. The underlying application source code, proprietary implementation, and private infrastructure are not included. All applicable rights remain with their respective owners.**

No open-source license (such as the MIT license used in separate ecosystem repositories) is granted for the DoRecord News Platform software, visual design system, or private workflows. Full notice: [NOTICE.md](NOTICE.md).

---

<div align="center">
  <img src="assets/branding/brand-lockup-strip.webp" alt="Hexatom | Aronar AI | DoRecord" height="54" />
  <br /><br />
  <strong>Engineered &amp; Curated by Pranav Raj Sahu &mdash; Hexatom Team / Aronar AI</strong>
</div>
