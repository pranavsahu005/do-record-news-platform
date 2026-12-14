<div align="center">

<img src="assets/banners/hero-banner.webp" alt="DoRecord News Platform — Engineered by Hexatom &amp; Aronar AI" width="100%" />

<br /><br />

<img src="https://img.shields.io/badge/Platform-Bilingual%20News%20%26%20Visual%20CMS-B91C1C?style=for-the-badge" alt="Platform Badge" />
<img src="https://img.shields.io/badge/Languages-English%20%2B%20Hindi%20Devanagari-0369A1?style=for-the-badge" alt="Languages Badge" />
<img src="https://img.shields.io/badge/Runtime-Cloudflare%20Workers%20%2B%20D1%20%2B%20ImageKit-0F172A?style=for-the-badge" alt="Runtime Badge" />
<img src="https://img.shields.io/badge/Notice-Proprietary%20Product%20Showcase-991B1B?style=for-the-badge" alt="Notice Badge" />

<br /><br />

[Overview](#1-product-overview) &bull;
[Preview](#2-product-preview) &bull;
[Capabilities](#3-platform-capabilities) &bull;
[Public Site](#4-public-news-experience) &bull;
[Admin CMS](#5-administrative-cms) &bull;
[Architecture](#8-technical-architecture) &bull;
[Tech Stack](#13-technology-stack) &bull;
[QA](#14-quality-assurance--testing) &bull;
[Credits &amp; Ecosystem](#17-development-credits--ecosystem-attribution) &bull;
[Notice](#20-proprietary-software-notice)

</div>

> **Public Showcase Notice:** This repository presents official product documentation, verified capabilities, architectural diagrams, and demonstration visuals for the **DoRecord News Platform**, engineered by **Hexatom** and **Aronar AI**. Underlying application source code, private APIs, databases, credentials, and client data are strictly excluded. See [NOTICE.md](NOTICE.md).

---

## 1. Product Overview

**DoRecord** is a production-deployed, bilingual (**English and Hindi Devanagari**) **Digital News Publishing Platform and Administrative CMS** engineered to give newsrooms full editorial and visual independence without relying on developers for routine publishing or website updates.

Built as a unified cloud software system rather than a static site, DoRecord combines a broadsheet reader website, a six-workspace mobile-ready Administrative CMS, visual slot and wireframe layout controls, database-driven website page editing, newsroom recruitment workflows, an automated 18-folder ImageKit CDN pipeline, and persistent Cloudflare D1 storage.

<div align="center">
  <img src="assets/infographics/responsive-ecosystem.webp" alt="DoRecord Responsive Product Ecosystem" width="100%" />
</div>

Deep dive: [Product Overview (`docs/PRODUCT_OVERVIEW.md`)](docs/PRODUCT_OVERVIEW.md)

---

## 2. Product Preview

Genuine product screenshots framed inside clean desktop and mobile presentation layouts:

<div align="center">
  <img src="assets/banners/showcase-desktop-pair.webp" alt="DoRecord Desktop Light and Dark Broadsheet Preview" width="100%" />
  <br /><br />
  <img src="assets/banners/showcase-mobile-pair.webp" alt="DoRecord Mobile Broadsheet and Article Reader Preview" width="84%" />
  <br /><br />
  <img src="assets/banners/showcase-admin-pair.webp" alt="DoRecord Sanitised Admin Workspace Preview" width="100%" />
</div>

---

## 3. Platform Capabilities

Every capability below has been verified directly against the delivered application:

| Domain | Verified Capabilities | Documentation |
| :--- | :--- | :--- |
| **Digital News Publishing** | Bilingual (EN/HI) broadsheet front page, category feeds, state &amp; district desks, trending cards, breaking wires, IST date archive, and search | [Features Guide](docs/FEATURES.md) |
| **Editorial &amp; Visual CMS** | Six-workspace admin console uniting Story Composer, Bulk Multi-Article Upload, deterministic News Cleaner, Visual Studio, Sections &amp; **Web Wireframe** | [Editorial Workflow](docs/EDITORIAL_WORKFLOW.md) |
| **Website Page Management** | Database-backed bilingual editing for About Us, Contact, Privacy, Terms, Corrections, Careers, and section headings with draft/publish isolation | [Features Guide](docs/FEATURES.md) |
| **Media &amp; Watermarking** | Direct ImageKit upload, WebP compression, **18 categorised media folders**, Media Library picker, and centralised transparent bottom-right watermarks | [Media Infrastructure](docs/MEDIA_INFRASTRUCTURE.md) |
| **Web Stories &amp; Multimedia** | Interactive `9:16` tap-through Web Stories studio, Blogs &amp; Explainers, curated Photo Gallery, Videos, Vertical Reels, and speech audio narration (TTS) | [Features Guide](docs/FEATURES.md) |
| **Recruitment &amp; Team Ops** | Public editorial careers portal, applicant tracking desk, candidate review actions, role-based staff governance, and editorial team showcase | [Security Overview](docs/SECURITY_OVERVIEW.md) |
| **SEO, Edge &amp; Verification** | Worker server-rendered Open Graph cards, RSS, XML &amp; News sitemaps, Cloudflare Workers + D1 persistence, unit tests, integration checks &amp; browser QA | [QA Report](docs/QUALITY_ASSURANCE.md) |

---

## 4. Public News Experience

Key public broadsheet, reading, vertical story, and mobile captures (complete screenshot gallery in [Features Guide](docs/FEATURES.md)):

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/home-light.webp" alt="Desktop Homepage Light Mode" />
      <br /><strong>Broadsheet Front Page (Light Mode)</strong>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/article-reader.webp" alt="Article Reader Typography and Audio Controls" />
      <br /><strong>Article Reader, Typography &amp; Audio TTS</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/sports-regional.webp" alt="Sports Desk and Regional Filter" />
      <br /><strong>Sports Desk &amp; Regional Filter Bar</strong>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/web-stories.webp" alt="Visual Web Stories Hub" />
      <br /><strong>9:16 Visual Web Stories Hub</strong>
    </td>
  </tr>
</table>

---

## 5. Administrative CMS

Sanitised captures from an **isolated local synthetic demonstration dataset** (additional admin screens in [Features Guide](docs/FEATURES.md)):

<table>
  <tr>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-dashboard.webp" alt="Admin Dashboard Overview" />
      <br /><strong>Newsroom Dashboard &amp; Quotas</strong>
    </td>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-composer.webp" alt="Article Composer with News Cleaner" />
      <br /><strong>Story Composer &amp; News Cleaner</strong>
    </td>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-visual-carousel.webp" alt="Web Wireframe and Visual Studio" />
      <br /><strong>Synchronized Web Wireframe</strong>
    </td>
  </tr>
</table>

---

## 6. Editorial & Publishing Workflows

<div align="center">
  <img src="assets/diagrams/editorial-workflow.webp" alt="Editorial Publishing Workflow Diagram" width="100%" />
</div>

- **Three Synchronized Layout Modes:** Editors switch between **Visual Studio**, **Placement Room / Sections**, and **Web Wireframe** over one shared draft/live state.
- **Clean &amp; Format News + Bulk Upload:** Deterministic text formatting cleans pasted markdown/JSON drafts without altering facts while staging multi-story drafts safely before publication.
- Deep dive: [Editorial &amp; Publishing Workflows (`docs/EDITORIAL_WORKFLOW.md`)](docs/EDITORIAL_WORKFLOW.md)

---

## 7. Media Management Infrastructure

<div align="center">
  <img src="assets/diagrams/media-pipeline.webp" alt="Media Infrastructure Workflow Diagram" width="100%" />
</div>

- **18 Structured ImageKit Folders:** Separates editorial articles, Web Stories, blogs, team portraits, about photos, banners, careers, SEO assets, and brand marks automatically.
- **Transparent Aspect-Locked Watermarks:** Applies DoRecord&rsquo;s transparent corner mark (`~7–9%` scale, subtle opacity, zero white box) with container aspect cropping so cards never clip the bottom-right corner. Team portraits and logos remain excluded.
- Deep dive: [Media Infrastructure (`docs/MEDIA_INFRASTRUCTURE.md`)](docs/MEDIA_INFRASTRUCTURE.md)

---

## 8. Technical Architecture

<div align="center">
  <img src="assets/diagrams/system-architecture.webp" alt="High-Level System Architecture Diagram" width="100%" />
</div>

```mermaid
flowchart TB
    Users["Readers & Administrators<br/>(Desktop / Mobile / PWA)"] --> UI["DoRecord Public Website & Admin CMS<br/>(React 19 + TypeScript + Vite)"]
    UI --> Edge["Cloudflare Workers Edge Runtime<br/>(Static Assets + REST APIs + SSR SEO + Crons)"]
    Edge --> DB["Cloudflare D1 Edge Database"]
    Edge --> IK["ImageKit Media Infrastructure"]
    DB --> Out["Optimised Edge & CDN Delivery"]
    IK --> Out
```

Deep dive: [Technical Architecture (`docs/ARCHITECTURE.md`)](docs/ARCHITECTURE.md)

---

## 9. Database & Content Management

- **Persistent Cloudflare D1 Storage:** Relational storage governs articles, structured content blocks, draft/live homepage layouts, editable public website pages (`About`, `Contact`, `Privacy`, `Terms`, `Corrections`, `Recruitment`, banners), categories, regional hubs, Web Stories, blogs, media inventory, and audit logs.
- **Draft Isolation:** Homepage layout modifications and database-managed page updates save as isolated drafts until explicitly verified and published.

---

## 10. Security & Access Management

- **Server-Enforced RBAC & Auth:** Staff sessions use salted password hashing, `HttpOnly` cookies, CSRF protection, return-path validation, and hashed single-use emergency recovery codes enforced server-side across staff and applicant accounts.
- **Strict Secret Isolation:** All ImageKit private keys and runtime secrets reside exclusively inside encrypted server bindings, never in client bundles or public documentation.
- Deep dive: [Security Overview (`docs/SECURITY_OVERVIEW.md`)](docs/SECURITY_OVERVIEW.md)

---

## 11. Responsive Design

- **Desktop, Tablet &amp; Mobile Parity:** Asymmetric broadsheet grids adapt cleanly into touch-friendly mobile cards (`390px`+ verified with zero horizontal overflow), paired with bottom quick-access navigation and responsive admin drawers.
- **Motion &amp; Touch Safety:** Public smooth scrolling (`Lenis`) and GSAP reveals run on one unified clock while keeping mobile touch scrolling natural, respecting reduced-motion preferences, and keeping Admin CMS editors scroll-native.

---

## 12. Engineering & AI Development Workflow

<div align="center">
  <img src="assets/diagrams/engineering-workflow.webp" alt="Engineering and AI-Assisted Development Lifecycle" width="100%" />
</div>

AI coding agents, UX references, and review tools accelerated engineering velocity under structured human review and automated testing gates. Live published DoRecord journalism relies strictly on editorially authored and database-stored content.

Deep dive: [Engineering Workflow (`docs/ENGINEERING_WORKFLOW.md`)](docs/ENGINEERING_WORKFLOW.md)

---

## 13. Technology Stack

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

## 14. Quality Assurance & Testing

| Verification Check | Verified Result | Notes |
| :--- | :---: | :--- |
| **Shared Unit Test Suite** | **56 / 56 Passed** | Domain layout rules, cleaner/formatter, folder routing, watermarks, motion guards |
| **Frontend &amp; Worker TypeScript** | **Passed (0 Errors)** | Clean compilation across frontend and Cloudflare Worker targets |
| **Worker + D1 Integration Suite** | **Passed** | End-to-end APIs, draft isolation, media lifecycle, RBAC, and recovery flows |
| **ImageKit Folder &amp; Watermark Audit** | **Completed** | 18 canonical media categories structured; transparent corner watermark verified |
| **Automated Desktop &amp; Mobile Browser QA** | **Passed (Chromium)** | Responsive Light/Dark rendering, zero horizontal overflow, clean public routes |
| **Physical-Device Owner Acceptance** | **Pending** | Real-device client verification on physical Windows PC and mobile phones remains pending |

Details: [Quality Assurance &amp; Testing (`docs/QUALITY_ASSURANCE.md`)](docs/QUALITY_ASSURANCE.md)

---

## 15. Cloud Deployment Infrastructure

<div align="center">
  <img src="assets/infographics/production-infrastructure.webp" alt="Cloudflare Workers, D1 and ImageKit Production Infrastructure" width="100%" />
</div>

Serverless Cloudflare Workers serve compiled static assets alongside edge REST endpoints, server-rendered SEO metadata, and scheduled maintenance jobs backed by Cloudflare D1 and ImageKit CDN.

---

## 16. Product Use Cases

- Digital News Organisations &amp; Independent Online Publishers
- Bilingual / Regional District News Networks
- Editorial Teams Requiring Structured Review &amp; Bulk Imports
- Media Businesses, Digital Magazines &amp; Visual Web Story Outlets
- Content-Driven Organisations Seeking Custom Visual Wireframe CMS Builds

---

## 17. Development Credits & Ecosystem Attribution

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

## 18. Commercial Availability

Custom digital news platforms, bilingual editorial CMS suites, visual wireframe editors, and cloud media pipelines developed by **Hexatom** and **Aronar AI** are available for tailored commercial engagements scoped per organisation.

Details: [Commercial Availability (`docs/COMMERCIAL_AVAILABILITY.md`)](docs/COMMERCIAL_AVAILABILITY.md)

---

## 19. Contact & Professional Profiles

- **Engineering &amp; Technology Partners:** [Hexatom](https://hexatom-org.vercel.app/) &bull; [Aronar AI](https://aronar-ai.vercel.app/)
- **Founder &amp; Project Lead:** [Pranav Raj Sahu (Portfolio)](https://pranav005-portfolio.netlify.app/) &bull; [LinkedIn](https://www.linkedin.com/in/pranav-sahu-bb86b8234) &bull; [Instagram](https://www.instagram.com/the_future_of_explainer)
- **Public Product Reference:** `https://dorecord.in` &bull; `editorial@dorecord.in`

---

## 20. Proprietary Software Notice

**Copyright &copy; 2026 Pranav Raj Sahu &middot; Hexatom Team / Aronar AI. All Rights Reserved.**

> **This repository contains product documentation and demonstration assets only. The underlying application source code, proprietary implementation, and private infrastructure are not included. All applicable rights remain with their respective owners.**

No open-source license (such as the MIT license used in separate ecosystem repositories) is granted for the DoRecord News Platform software, visual design system, or private workflows. Full notice: [NOTICE.md](NOTICE.md).

---

<div align="center">
  <img src="assets/branding/brand-lockup-strip.webp" alt="Hexatom | Aronar AI | DoRecord" height="54" />
  <br /><br />
  <strong>Engineered &amp; Curated by Pranav Raj Sahu &mdash; Hexatom Team / Aronar AI</strong>
</div>
