<div align="center">

<img src="assets/banners/hero-banner.svg" alt="DoRecord News Platform — Engineered by Hexatom &amp; Aronar AI" width="100%" />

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
[Media](#7-media-management-infrastructure) &bull;
[Architecture](#8-technical-architecture) &bull;
[Tech Stack](#13-technology-stack) &bull;
[QA](#14-quality-assurance--testing) &bull;
[Commercial](#18-commercial-availability) &bull;
[Credits](#17-development-credits)

</div>

> **Public Showcase Notice:** This repository presents official product documentation, verified capabilities, architectural diagrams, and demonstration visuals for the **DoRecord News Platform**, engineered by **Hexatom** and **Aronar AI**. Underlying application source code, private APIs, databases, credentials, and client data are strictly excluded. See [NOTICE.md](NOTICE.md).

---

## 1. Product Overview

**DoRecord** is a production-deployed, bilingual (**English and Hindi Devanagari**) **Digital News Publishing Platform and Administrative CMS** engineered to give newsrooms full editorial and visual independence without relying on developers for routine publishing or website updates.

Built as a unified cloud software system rather than a static site, DoRecord combines a fast broadsheet reader website, a six-workspace mobile-ready Administrative CMS, visual drag-and-slot homepage controls, database-driven website page editing, newsroom recruitment workflows, an automated 18-folder ImageKit CDN pipeline, and persistent Cloudflare D1 storage.

<div align="center">
  <img src="assets/infographics/responsive-ecosystem.svg" alt="DoRecord Responsive Product Ecosystem" width="100%" />
</div>

Further context: [Product Overview (`docs/PRODUCT_OVERVIEW.md`)](docs/PRODUCT_OVERVIEW.md)

---

## 2. Product Preview

Real product captures inside clean desktop and mobile presentation frames:

<div align="center">
  <img src="assets/banners/showcase-desktop-pair.webp" alt="DoRecord Desktop Light and Dark Broadsheet Preview" width="100%" />
  <br /><br />
  <img src="assets/banners/showcase-mobile-pair.webp" alt="DoRecord Mobile Broadsheet and Article Reader Preview" width="88%" />
  <br /><br />
  <img src="assets/banners/showcase-admin-pair.webp" alt="DoRecord Sanitised Admin Workspace Preview" width="100%" />
</div>

---

## 3. Platform Capabilities

Every capability below has been verified directly against the delivered application:

| Domain | Verified Capabilities | Reference |
| :--- | :--- | :--- |
| **Digital News Publishing** | Bilingual (EN/HI) broadsheet front page, category feeds, state & district desks, trending cards, breaking wires, IST date archive, and search | [Features Guide](docs/FEATURES.md) |
| **Editorial & Visual CMS** | Six-workspace admin console uniting Story Composer, Bulk Multi-Article Upload, deterministic News Cleaner, Visual Studio, Sections & **Web Wireframe** | [Editorial Workflow](docs/EDITORIAL_WORKFLOW.md) |
| **Website Page Management** | Database-backed bilingual editing for About Us, Contact, Privacy, Terms, Corrections, Careers, and section headings with draft/publish isolation | [Features Guide](docs/FEATURES.md) |
| **Media & Watermarking** | Direct ImageKit upload, WebP compression, **18 categorised media folders**, Media Library picker, and centralised transparent bottom-right watermarks | [Media Infrastructure](docs/MEDIA_INFRASTRUCTURE.md) |
| **Web Stories & Multimedia** | Interactive `9:16` tap-through Web Stories studio, Blogs & Explainers, curated Photo Gallery, Videos, Vertical Reels, and speech audio narration (TTS) | [Features Guide](docs/FEATURES.md) |
| **Recruitment & Team Ops** | Public editorial careers portal, applicant tracking desk, candidate review actions, role-based staff governance, and editorial team showcase | [Security Overview](docs/SECURITY_OVERVIEW.md) |
| **SEO, Edge & Verification** | Worker server-rendered Open Graph cards, RSS, XML & News sitemaps, Cloudflare Workers + D1 persistence, unit tests, integration checks & browser QA | [QA Report](docs/QUALITY_ASSURANCE.md) |

---

## 4. Public News Experience

All public screenshots below are captured directly from the live broadsheet interface across Light mode, Dark mode, desktop (`1440px`), and mobile (`390px`):

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/home-light.webp" alt="Desktop Homepage Light Mode" />
      <br /><strong>Broadsheet Homepage (Light Canvas)</strong>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/home-dark.webp" alt="Desktop Homepage Dark Mode" />
      <br /><strong>Broadsheet Homepage (Dark Mode)</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/navigation-trending.webp" alt="Top Picks Carousel and Trending Now" />
      <br /><strong>Top Picks Spotlight &amp; Trending Now Carousel</strong>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/sports-regional.webp" alt="Sports Desk and Regional Filter" />
      <br /><strong>Sports Desk &amp; Regional Filter Bar</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/article-reader.webp" alt="Article Reader Typography and Audio Controls" />
      <br /><strong>Article Reader, Typography Controls &amp; Audio TTS</strong>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/web-stories.webp" alt="Visual Web Stories Hub" />
      <br /><strong>9:16 Visual Web Stories Hub</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/blogs-multimedia.webp" alt="Blogs and Explainers Hub" />
      <br /><strong>Newsroom Blogs &amp; Civic Explainers</strong>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/about-us.webp" alt="About Us Editorial Mission" />
      <br /><strong>About Us &amp; Engineering Credits</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop/careers.webp" alt="Careers and Recruitment Portal" />
      <br /><strong>Editorial Careers &amp; Application Portal</strong>
    </td>
    <td align="center" width="50%">
      <table>
        <tr>
          <td width="50%"><img src="assets/screenshots/mobile/mobile-home.webp" alt="Mobile Broadsheet" /></td>
          <td width="50%"><img src="assets/screenshots/mobile/mobile-article.webp" alt="Mobile Article Reader" /></td>
        </tr>
      </table>
      <strong>Mobile Front Page &amp; Article Reading View</strong>
    </td>
  </tr>
</table>

---

## 5. Administrative CMS

Sanitised screenshots below were captured from an **isolated local synthetic demonstration dataset** to illustrate actual CMS workflows without exposing real operator identities, emails, private URLs, or production records:

<table>
  <tr>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-dashboard.webp" alt="Admin Dashboard Overview" />
      <br /><strong>Newsroom Dashboard &amp; Quotas</strong>
    </td>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-articles.webp" alt="Article Management Table" />
      <br /><strong>Stories &amp; Publication Management</strong>
    </td>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-composer.webp" alt="Article Composer with News Cleaner" />
      <br /><strong>Story Composer &amp; Clean Formatter</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-media-library.webp" alt="Categorised ImageKit Media Library" />
      <br /><strong>Categorised Media Library</strong>
    </td>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-website-pages.webp" alt="Database Website Page Management" />
      <br /><strong>Website Pages Editor (D1 CMS)</strong>
    </td>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-categories-regions.webp" alt="Categories and Regions Management" />
      <br /><strong>Dynamic Categories &amp; Regions</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-visual-carousel.webp" alt="Web Wireframe and Visual Studio" />
      <br /><strong>Synchronized Web Wireframe</strong>
    </td>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-webstories.webp" alt="Web Stories Studio" />
      <br /><strong>Web Stories Studio</strong>
    </td>
    <td align="center" width="33.3%">
      <img src="assets/screenshots/admin-demo/admin-recruitment.webp" alt="Hiring Desk Management" />
      <br /><strong>Editorial Hiring Desk</strong>
    </td>
  </tr>
</table>

---

## 6. Editorial & Publishing Workflows

<div align="center">
  <img src="assets/diagrams/editorial-workflow.svg" alt="Editorial Publishing Workflow Diagram" width="100%" />
</div>

- **Three Synchronized Layout Modes:** Editors switch freely between **Visual Studio**, **Placement Room / Sections**, and **Web Wireframe** against a single shared draft/live layout configuration.
- **Clean & Format News + Bulk Upload:** Deterministic text normalization cleans pasted markdown/JSON drafts without altering facts, while bulk upload stages multi-story drafts safely before publication.
- Deep dive: [Editorial & Publishing Workflows (`docs/EDITORIAL_WORKFLOW.md`)](docs/EDITORIAL_WORKFLOW.md)

---

## 7. Media Management Infrastructure

<div align="center">
  <img src="assets/diagrams/media-pipeline.svg" alt="Media Infrastructure Workflow Diagram" width="100%" />
</div>

- **Zero Manual Cloud Storage Friction:** Every image editor offers **Upload Image**, **Media Library**, and **Image URL** controls.
- **18 Structured ImageKit Folders:** Separates editorial photography, Web Stories, blogs, team portraits, about photos, banners, careers, SEO assets, and brand marks automatically.
- **Transparent Aspect-Locked Watermarks:** Applies DoRecord's transparent corner mark (`~7–9%` proportional scale, subtle opacity, zero white background) with container aspect cropping so cards never clip the bottom-right corner across desktop, tablet, or mobile. Team portraits, logos, and UI chrome remain excluded.
- Deep dive: [Media Infrastructure (`docs/MEDIA_INFRASTRUCTURE.md`)](docs/MEDIA_INFRASTRUCTURE.md)

---

## 8. Technical Architecture

<div align="center">
  <img src="assets/diagrams/system-architecture.svg" alt="High-Level System Architecture Diagram" width="100%" />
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

- **Persistent Cloudflare D1 Storage:** Structured relational storage governs articles, rich content blocks, draft/live homepage layouts, editable public website pages (`About`, `Contact`, `Privacy`, `Terms`, `Corrections`, `Recruitment`, banners), categories, regional hubs, Web Stories, blogs, media inventory, and audit activity.
- **Draft Isolation:** Homepage layout modifications and database-managed page updates save as isolated drafts until explicitly verified and published.

---

## 10. Security & Access Management

- **Server-Enforced RBAC & Auth:** Staff sessions rely on salted password hashing, `HttpOnly` cookies, CSRF protection, return-path validation, and hashed single-use emergency recovery codes enforced server-side across staff and applicant accounts.
- **Strict Secret Isolation:** All ImageKit private keys and runtime secrets reside strictly inside encrypted server bindings, never in client bundles or public files.
- Deep dive: [Security Overview (`docs/SECURITY_OVERVIEW.md`)](docs/SECURITY_OVERVIEW.md)

---

## 11. Responsive Design

- **Desktop, Tablet & Mobile Parity:** Asymmetric 12-column desktop broadsheet collapses cleanly into touch-friendly mobile cards (`390px`+ verified with zero horizontal overflow), paired with bottom quick-access bars and responsive CMS admin drawers.
- **Motion & Touch Safety:** Public smooth scrolling (`Lenis`) and GSAP reveals run on one unified ticker clock while keeping mobile touch scrolling natural, respecting OS reduced-motion preferences with an explicit visitor toggle, and keeping Admin CMS editors scroll-native.

---

## 12. Engineering & AI Development Workflow

<div align="center">
  <img src="assets/diagrams/engineering-workflow.svg" alt="Engineering and AI-Assisted Development Lifecycle" width="100%" />
</div>

AI coding agents, design tools, and specification review tools assisted engineering velocity under structured human review and automated testing gates. Live published DoRecord journalism relies strictly on editorially authored and database-stored content.

Deep dive: [Engineering Workflow (`docs/ENGINEERING_WORKFLOW.md`)](docs/ENGINEERING_WORKFLOW.md)

---

## 13. Technology Stack

### Production Runtime & Cloud Infrastructure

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

### Engineering, Testing & AI Development Tools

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

Full breakdown including Design & UX research approach: [Technology Stack (`docs/TECHNOLOGY_STACK.md`)](docs/TECHNOLOGY_STACK.md)

---

## 14. Quality Assurance & Testing

| Verification Check | Verified Result | Notes |
| :--- | :---: | :--- |
| **Shared Unit Test Suite** | **56 / 56 Passed** | Domain layout rules, cleaner/formatter, folder routing, watermarks, motion guards |
| **Frontend & Worker TypeScript** | **Passed (0 Errors)** | Clean compilation across frontend and Cloudflare Worker targets |
| **Worker + D1 Integration Suite** | **Passed** | End-to-end APIs, draft isolation, media lifecycle, RBAC, and recovery flows |
| **ImageKit Folder & Watermark Audit** | **Completed** | 18 canonical media categories structured; transparent corner watermark verified |
| **Automated Desktop & Mobile Browser QA** | **Passed (Chromium)** | Responsive Light/Dark rendering, zero horizontal overflow, clean public routes |
| **Physical-Device Owner Acceptance** | **Pending** | Real-device client verification on physical Windows PC and mobile phones remains pending |

Details: [Quality Assurance & Testing (`docs/QUALITY_ASSURANCE.md`)](docs/QUALITY_ASSURANCE.md)

---

## 15. Cloud Deployment Infrastructure

<div align="center">
  <img src="assets/infographics/production-infrastructure.svg" alt="Production Deployment Infrastructure Overview" width="100%" />
</div>

- Serverless Cloudflare Workers serve the compiled React/Vite asset bundle alongside edge REST endpoints, server-rendered SEO metadata, and scheduled maintenance jobs backed by Cloudflare D1 and ImageKit CDN.

---

## 16. Product Use Cases

DoRecord demonstrates a turnkey software foundation adaptable for:

- Digital News Organisations & Independent Online Publishers
- Bilingual / Regional District News Networks
- Editorial Teams Requiring Structured Review & Bulk Imports
- Media Businesses, Digital Magazines & Visual Web Story Outlets
- Content-Driven Organisations Seeking Custom Visual Wireframe CMS Builds

---

## 17. Development Credits

**DoRecord News Platform — Engineered by Hexatom & Aronar AI**

| Role | Credit | Verified Profile / Reference |
| :--- | :--- | :--- |
| **Founder & Project Lead** | **Pranav Raj Sahu** | [Portfolio](https://pranav005-portfolio.netlify.app/) &bull; [LinkedIn](https://www.linkedin.com/in/pranav-sahu-bb86b8234/) &bull; [Instagram](https://www.instagram.com/the_future_of_explainer/) &bull; [GitHub (`@pranavsahu005`)](https://github.com/pranavsahu005) |
| **Backend Development & Project Coordination** | **Saif Alam** | [GitHub (`@Saif7033`)](https://github.com/Saif7033) |
| **Ecosystem Brand Reference** | **Wear Tome** | [GitHub (`@weartome`)](https://github.com/weartome) &mdash; Ecosystem retail/e-commerce brand reference within the broader Hexatom &amp; Aronar AI portfolio (not listed as a DoRecord code contributor) |

---

## 18. Commercial Availability

Custom digital news platforms, bilingual editorial CMS suites, visual wireframe editors, and cloud media pipelines developed by **Hexatom** and **Aronar AI** are available for tailored commercial engagements and custom deployments scoped per organisation.

Details: [Commercial Availability (`docs/COMMERCIAL_AVAILABILITY.md`)](docs/COMMERCIAL_AVAILABILITY.md)

---

## 19. Contact & Professional Profiles

- **Engineering Partner:** [Hexatom](https://hexatom-org.vercel.app/)
- **Technology & AI Partner:** [Aronar AI](https://aronar-ai.vercel.app/)
- **Founder & Project Lead:** [Pranav Raj Sahu — LinkedIn](https://www.linkedin.com/in/pranav-sahu-bb86b8234/) &bull; [Portfolio](https://pranav005-portfolio.netlify.app/) &bull; [Instagram](https://www.instagram.com/the_future_of_explainer/)
- **GitHub Ecosystem:** [`@pranavsahu005`](https://github.com/pranavsahu005) &bull; [`@Saif7033`](https://github.com/Saif7033) &bull; [`@weartome`](https://github.com/weartome)
- **Public Product Inquiry Reference:** `https://dorecord.in` &bull; `editorial@dorecord.in`

---

## 20. Proprietary Software Notice

> **This repository contains product documentation and demonstration assets only. The underlying application source code, proprietary implementation, and private infrastructure are not included. All applicable rights remain with their respective owners.**

No open-source license is granted for any application design, code, or editorial asset described herein. Full notice: [NOTICE.md](NOTICE.md).

---

<div align="center">
  <img src="assets/branding/hexatom-logo.webp" height="32" alt="Hexatom" />&nbsp;&nbsp;&nbsp;&bull;&nbsp;&nbsp;&nbsp;
  <img src="assets/branding/aronar-logo.webp" height="30" alt="Aronar AI" />&nbsp;&nbsp;&nbsp;&bull;&nbsp;&nbsp;&nbsp;
  <img src="assets/branding/dorecord-logo.webp" height="30" alt="DoRecord" />
  <br /><br />
  <strong>Engineered by Hexatom &amp; Aronar AI</strong> &bull;
  <a href="https://www.linkedin.com/in/pranav-sahu-bb86b8234/">LinkedIn</a> &bull;
  <a href="https://www.instagram.com/the_future_of_explainer/">Instagram</a> &bull;
  <a href="https://github.com/pranavsahu005">GitHub (@pranavsahu005)</a> &bull;
  <a href="https://github.com/Saif7033">@Saif7033</a> &bull;
  <a href="https://github.com/weartome">@weartome</a>
  <br />
  <sub>Copyright &copy; 2026 Hexatom &amp; Aronar AI. All Rights Reserved. Proprietary Product Showcase — Not Open Source.</sub>
</div>
