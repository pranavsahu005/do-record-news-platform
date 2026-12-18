<div align="center">

<img src="assets/banners/hero-banner.webp" alt="DoRecord News Platform — Engineered by Hexatom & Aronar AI" width="100%" />

<br />
<br />

<a href="https://dorecord.in">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/dorecord-logo-dark-theme.webp" />
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/dorecord-logo-light-theme.webp" />
    <img src="assets/branding/dorecord-logo-light-theme.webp" alt="Do Record Official Logo" width="220" />
  </picture>
</a>

# Do Record &mdash; Bilingual Digital News Platform & Editorial CMS

**Production-Deployed English & Hindi Devanagari Broadsheet, Offline-Capable PWA, Interactive Pan-India Coverage Map, Branded Motion System & Multi-Workspace Newsroom CMS**

<p>
  <a href="https://dorecord.in">
    <img src="https://img.shields.io/badge/Visit_Live_Website-dorecord.in-B91C1C?style=for-the-badge&logo=googlechrome&logoColor=FFFFFF" alt="Visit Live Website — https://dorecord.in" />
  </a>
  <img src="https://img.shields.io/badge/Status-Live_in_Production-15803D?style=for-the-badge" alt="Status: Live in Production" />
  <img src="https://img.shields.io/badge/Languages-English_%2B_Hindi_Devanagari-1D4ED8?style=for-the-badge" alt="English and Hindi Devanagari" />
  <img src="https://img.shields.io/badge/Edge_Runtime-Cloudflare_Workers_%2B_D1_%2B_ImageKit-0F172A?style=for-the-badge&logo=cloudflare&logoColor=F38020" alt="Cloudflare Workers, D1 and ImageKit" />
</p>

<p>
  <a href="https://dorecord.in"><strong>Visit Live Website (dorecord.in)</strong></a> &bull;
  <a href="#2-live-website--production-status">Production Status</a> &bull;
  <a href="#5-desktop--mobile-production-previews">Production Previews</a> &bull;
  <a href="#6-brand-identity-social-media--promotional-showcase">Marketing &amp; Social Designs</a> &bull;
  <a href="#12-high-level-system-architecture">Architecture</a> &bull;
  <a href="#19-contact--professional-profiles">Credits &amp; Contact</a>
</p>

</div>

> **Public Portfolio Showcase Notice:** This public repository presents official product documentation, live production captures, conceptual architecture diagrams, and creative branding assets for the **DoRecord News Platform**, engineered by **Hexatom** and **Aronar AI**. The underlying application source code, private administrative endpoints, authentication secrets, and database records are maintained strictly in a separate private repository. See [NOTICE.md](NOTICE.md).

---

## 1. Project Overview & Objectives

**Do Record** ([dorecord.in](https://dorecord.in)) is a custom-developed, production-deployed bilingual (**English and Hindi Devanagari**) digital news publishing platform engineered for fast Indian mobile readership, verified editorial accountability, and complete non-technical newsroom independence.

Instead of relying on rigid off-the-shelf blog templates, DoRecord unifies four cohesive layers in a single edge-native system:
1. **A Bilingual Broadsheet Reader Experience:** Crisp newsprint typography (`#FAF9F6` / `#0B0C0E`), Hindi & English edition switching, audio narration, topic and district feeds, Web Stories, Video Dispatches, and a dedicated FAQ & Policy suite.
2. **Visual & Interactive Journalism:** Right-to-left breaking news wire, Trending cards, an interactive geographic India Coverage Map across **28 States & 8 Union Territories**, and custom GSAP + Lenis motion choreography.
3. **A Role-Based Editorial Newsroom CMS:** Synchronized homepage layout studios, review queues, bilingual article composition, recruitment & hiring workflows, and 18-folder ImageKit media governance.
4. **Full Brand Identity & Campaign System:** Editorial mastheads, transparent brand marks for light/dark environments, desktop/mobile launch creatives, and vertical Instagram Stories campaigns.

### Visual Identity & Design Tokens

| Role | Token Name | Hex Value | Surface & Typography Usage |
| :--- | :--- | :---: | :--- |
| **Editorial Paper Canvas** | Warm Newsprint | `#FAF9F6` | Primary light-mode reading canvas reducing glare on long-form Hindi & English text |
| **Secondary Surface** | Soft Stone | `#F2F0EA` | Elevated story cards, district filters, reading settings, and inspector panels |
| **Dark Mode Surface** | Deep Obsidian | `#0B0C0E` | High-contrast night reading palette preserving warm ink hierarchy |
| **Masthead Ink** | Charcoal Ink | `#141413` | Broadsheet headers, English headlines, and breaking ticker backdrop |
| **Newsroom Accent** | DoRecord Crimson | `#B91C1C` | `BREAKING` badges, active navigation indicators, progress bars, and primary CTAs |
| **Structural Rule** | Stone Hairline | `#E5E0D6` | Broadsheet column dividers, card framing, and editorial masthead separators |

### Project Ecosystem Mind Map

```mermaid
mindmap
  root((DoRecord News Platform))
    Public Broadsheet (dorecord.in)
      English & Hindi Devanagari Editions
      Breaking Wire & Trending Carousels
      28 States & 8 UTs India Map
      Visual Web Stories & Video Dispatches
      Article Reader, TTS Audio & Preferences
      About Us, Editorial Team & FAQ
      Privacy, Terms & Corrections Policy
      PWA Support & Branded Loading
    Administrative CMS (Private)
      Overview KPIs & IST Calendar
      Drafts & Editorial Review Queue
      Article Composer & Clean Formatter
      Synchronized Visual Layout Editors
      Website Pages & FAQ Editor
      18-Folder ImageKit Media Library
      Hiring Desk, Custom Forms & Invites
      RBAC & Backup Exports
    Cloudflare & Security Edge
      Cloudflare Workers Runtime & SSR
      Cloudflare D1 Relational SQLite
      ImageKit CDN & Watermarks
      Resend Verified Email OTP
      Cloudflare Turnstile & CSP
    Brand & Marketing Studio
      Light & Dark Adaptive Marks
      4:5 LinkedIn & Feed Posters
      9:16 Instagram Story Campaigns
      Bilingual Launch Announcements
```

---

## 2. Live Website & Production Status

| Attribute | Production Configuration |
| :--- | :--- |
| **Official Live Website** | **[Visit Do Record &rarr; https://dorecord.in](https://dorecord.in)** |
| **Canonical Redirect Policy** | `www.dorecord.in/*` permanently redirects (`HTTP 301`) &rarr; `https://dorecord.in/*` preserving path &amp; query string |
| **Deployment Status** | **Live in Production** on Cloudflare Workers Edge &amp; Cloudflare D1 |
| **Languages Supported** | English &amp; Hindi Devanagari (`EN` / `हिन्दी` toggle + `Noto Sans Devanagari` ergonomics) |
| **Media CDN** | ImageKit (`WebP` optimization, responsive sizes, toggleable transparent editorial watermark) |
| **Email &amp; Bot Protection** | Resend transactional email OTP (`auth.dorecord.in`) + Cloudflare Turnstile verification |

---

## 3. Table of Contents

1. [Project Overview & Objectives](#1-project-overview--objectives)
2. [Live Website & Production Status](#2-live-website--production-status)
3. [Table of Contents](#3-table-of-contents)
4. [Development Milestones](#4-development-milestones)
5. [Desktop & Mobile Production Previews](#5-desktop--mobile-production-previews)
6. [Brand Identity, Social Media & Promotional Showcase](#6-brand-identity-social-media--promotional-showcase)
7. [Public-Facing News Platform Features](#7-public-facing-news-platform-features)
8. [Editorial & Content-Management Capabilities](#8-editorial--content-management-capabilities)
9. [Writer, Manager & Recruitment Workflows](#9-writer-manager--recruitment-workflows)
10. [Responsive Design, Branded Loading & GSAP Motion](#10-responsive-design-branded-loading--gsap-motion)
11. [Technology Stack](#11-technology-stack)
12. [High-Level System Architecture & Diagrams](#12-high-level-system-architecture--diagrams)
13. [Cloudflare Edge, Database & Media Architecture](#13-cloudflare-edge-database--media-architecture)
14. [Authentication & Security Overview](#14-authentication--security-overview)
15. [Performance, PWA & SEO Structured Data](#15-performance-pwa--seo-structured-data)
16. [Testing & Quality Assurance Results](#16-testing--quality-assurance-results)
17. [Repository Map & Showcase Documentation](#17-repository-map--showcase-documentation)
18. [Source Code Availability & Commercial Scope](#18-source-code-availability--commercial-scope)
19. [Contact & Professional Profiles](#19-contact--professional-profiles)

---

## 4. Development Milestones

- **Phase 1 &mdash; Bilingual Broadsheet Foundation:** Built the newsprint/obsidian UI system, asymmetric desktop/mobile bento layouts, Devanagari font stacks, Weather/AQI switcher, audio TTS reader, and multi-workspace Admin CMS.
- **Phase 2 &mdash; Cloudflare Workers & D1 Edge Migration:** Migrated backend APIs, FTS5 search, 18-folder ImageKit pipeline, transparent editorial watermarking, and SSR metadata/sitemaps to Cloudflare Workers + D1.
- **Phase 3 &mdash; Editorial Governance & Interactive India Coverage:** Implemented granular role-based access control (RBAC), pre-publication editorial review queues, pan-India geographic SVG map (28 States &amp; 8 UTs), and verified regional news ingestion.
- **Phase 4 &mdash; Production Launch, Email OTP & Turnstile:** Activated production domain `https://dorecord.in`, Resend verified sender authentication (`auth.dorecord.in`), Cloudflare Turnstile protection, `www` &rarr; apex `301` redirect, FAQ page, branded paper loading screen, default-active GSAP transitions, and full SEO schema coverage.

---

## 5. Desktop & Mobile Production Previews

> **All screenshots below were freshly captured directly from the live production website ([https://dorecord.in](https://dorecord.in)) after full font, image, API, and GSAP reveal settlement.** Click any image to inspect full-resolution artwork.

### 5.1 Live Desktop Homepage (Light & Dark Editorial Modes)

<p align="center">
  <a href="assets/screenshots/desktop/home-light.webp">
    <img src="assets/screenshots/desktop/home-light.webp" alt="Do Record Live Production Homepage — Light Mode (1440x900)" width="100%" />
  </a>
  <br />
  <sub><strong>Live Broadsheet Homepage (Light Mode &middot; 1440&times;900):</strong> Masthead, regional edition strip, 54s Breaking News ticker, hero lead dispatch, Desk Dispatches, and Rapid Wire.</sub>
</p>

<br />

<p align="center">
  <a href="assets/screenshots/desktop/home-dark.webp">
    <img src="assets/screenshots/desktop/home-dark.webp" alt="Do Record Live Production Homepage — Dark Mode (1440x900)" width="100%" />
  </a>
  <br />
  <sub><strong>Live Broadsheet Homepage (Dark Mode &middot; 1440&times;900):</strong> Adaptive Obsidian palette maintaining high-contrast readability across headlines and navigation.</sub>
</p>

### 5.2 Core Public Reading & Interactive Experiences (Desktop)

<table>
  <tr>
    <td width="50%" align="center">
      <a href="assets/screenshots/desktop/article-reader.webp">
        <img src="assets/screenshots/desktop/article-reader.webp" alt="Do Record Article Reader View" width="100%" />
      </a>
      <br />
      <sub><strong>Article Reading Experience:</strong> Clean serif/Devanagari editorial typography, breadcrumbs, watermarked imagery, and audio/reading tools.</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/screenshots/desktop/india-coverage-map.webp">
        <img src="assets/screenshots/desktop/india-coverage-map.webp" alt="Interactive Pan-India Coverage Map" width="100%" />
      </a>
      <br />
      <sub><strong>Interactive Pan-India Coverage Map:</strong> Political SVG map covering all 28 States &amp; 8 Union Territories synced to regional dispatches.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/screenshots/desktop/web-stories.webp">
        <img src="assets/screenshots/desktop/web-stories.webp" alt="Visual Web Stories" width="100%" />
      </a>
      <br />
      <sub><strong>Visual Web Stories:</strong> 4 canonical regional stories with 16 distinct cover &amp; slide visuals for swipeable storytelling.</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/screenshots/desktop/videos-dispatches.webp">
        <img src="assets/screenshots/desktop/videos-dispatches.webp" alt="Video Reports and Explainers" width="100%" />
      </a>
      <br />
      <sub><strong>Video Reports &amp; Explainers:</strong> Category-filterable video dispatches with privacy-enhanced YouTube playback.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/screenshots/desktop/about-us.webp">
        <img src="assets/screenshots/desktop/about-us.webp" alt="About Us and Editorial Team" width="100%" />
      </a>
      <br />
      <sub><strong>About Us &amp; Editorial Team:</strong> Newsroom leadership, editorial &amp; operations team, and engineering partner attribution.</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/screenshots/desktop/faq-page.webp">
        <img src="assets/screenshots/desktop/faq-page.webp" alt="Do Record FAQ Page" width="100%" />
      </a>
      <br />
      <sub><strong>Editorial &amp; Reader FAQ (<code>/faq</code>):</strong> 15 bilingual Q&amp;As explaining free reader access, AI transparency, privacy, and corrections.</sub>
    </td>
  </tr>
</table>

### 5.3 Mobile Reader Experience (`393×852` Live Production Captures)

<table>
  <tr>
    <td width="50%" align="center">
      <a href="assets/screenshots/mobile/mobile-home.webp">
        <img src="assets/screenshots/mobile/mobile-home.webp" alt="Do Record Mobile Broadsheet Homepage" width="280" />
      </a>
      <br />
      <sub><strong>Mobile Broadsheet Home:</strong> Compact masthead, clean Breaking wire, and swipe-friendly edition bar.</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/screenshots/mobile/mobile-article.webp">
        <img src="assets/screenshots/mobile/mobile-article.webp" alt="Do Record Mobile Article Reader" width="280" />
      </a>
      <br />
      <sub><strong>Mobile Article Reader:</strong> Comfortable Hindi/English typography with auto-hiding mobile reading bar.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="assets/screenshots/mobile/mobile-videos.webp">
        <img src="assets/screenshots/mobile/mobile-videos.webp" alt="Do Record Mobile Videos Page" width="280" />
      </a>
      <br />
      <sub><strong>Mobile Video Dispatches:</strong> Responsive mobile video grid with clean spacing and zero text overlap.</sub>
    </td>
    <td width="50%" align="center">
      <a href="assets/screenshots/mobile/mobile-reading-settings.webp">
        <img src="assets/screenshots/mobile/mobile-reading-settings.webp" alt="Mobile Reading Settings Modal" width="280" />
      </a>
      <br />
      <sub><strong>Reading Settings Dialog:</strong> Light/Dark/Reader surface switcher, A&minus;/A+ text size, font styling, and motion preference controls.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <strong>Explore sanitised CMS workflow demonstrations (synthetic showcase records):</strong> <a href="docs/SCREENSHOT_GALLERY.md"><strong>Open Visual Archive (<code>docs/SCREENSHOT_GALLERY.md</code>)</strong></a>
</p>

---

## 6. Brand Identity, Social Media & Promotional Showcase

> **Promotional Artwork vs. Production Captures:** The graphics in this section are original editorial marketing posters, launch announcements, and vertical social media creatives designed for **DoRecord** and engineered alongside **Hexatom &times; Aronar AI**. Actual live website UI screenshots are shown separately in Section 5 above.

### 6.1 Brand Identity & GitHub Adaptive Marks

<table>
  <tr>
    <td width="34%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/branding/dorecord-logo-dark-theme.webp" />
        <source media="(prefers-color-scheme: light)" srcset="assets/branding/dorecord-logo-light-theme.webp" />
        <img src="assets/branding/dorecord-logo-light-theme.webp" alt="DoRecord Brand Logo" height="44" />
      </picture>
      <br /><sub><strong>Do Record</strong> &mdash; Publication Identity</sub>
    </td>
    <td width="33%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/branding/hexatom-logo-dark-theme.webp" />
        <source media="(prefers-color-scheme: light)" srcset="assets/branding/hexatom-logo-light-theme.webp" />
        <img src="assets/branding/hexatom-logo-light-theme.webp" alt="Hexatom Logo" height="40" />
      </picture>
      <br /><sub><strong>Hexatom</strong> &mdash; Technology &amp; Systems</sub>
    </td>
    <td width="33%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/branding/aronar-logo-dark-theme.webp" />
        <source media="(prefers-color-scheme: light)" srcset="assets/branding/aronar-logo-light-theme.webp" />
        <img src="assets/branding/aronar-logo-light-theme.webp" alt="Aronar AI Logo" height="40" />
      </picture>
      <br /><sub><strong>Aronar AI</strong> &mdash; AI Engineering &amp; R&amp;D</sub>
    </td>
  </tr>
</table>

### 6.2 Website Launch & Promotional Banners (Landscape Full-Width)

<p align="center">
  <a href="docs/assets/marketing/banner-india-readers-ribbon.webp">
    <img src="docs/assets/marketing/banner-india-readers-ribbon.webp" alt="DoRecord — India Readers Editorial Campaign Banner" width="100%" />
  </a>
  <br />
  <sub><strong>National Reader Campaign Artwork:</strong> Bridging traditional print generations and digital smartphone readers across India (also featured on live <code>/faq</code>).</sub>
</p>

<br />

<p align="center">
  <a href="assets/banners/showcase-desktop-pair.webp">
    <img src="assets/banners/showcase-desktop-pair.webp" alt="DoRecord Desktop Platform Launch Presentation" width="100%" />
  </a>
  <br />
  <sub><strong>LinkedIn &amp; Client Launch Presentation Banner:</strong> Desktop &amp; multi-device broadsheet platform showcase.</sub>
</p>

<br />

<p align="center">
  <a href="assets/banners/showcase-mobile-pair.webp">
    <img src="assets/banners/showcase-mobile-pair.webp" alt="DoRecord Mobile Reading Experience Promotional Poster" width="100%" />
  </a>
  <br />
  <sub><strong>Mobile Launch &amp; App Awareness Poster:</strong> Highlighting smartphone broadsheet ergonomics and bilingual Hindi/English navigation.</sub>
</p>

### 6.3 Social Media & LinkedIn Editorial Campaign Posters (`4:5`)

<table>
  <tr>
    <td width="33%" align="center">
      <a href="docs/assets/marketing/poster-bihar-news-phone.webp">
        <img src="docs/assets/marketing/poster-bihar-news-phone.webp" alt="Bihar News, Right on Your Phone" width="100%" />
      </a>
      <br />
      <sub><strong>&ldquo;बिहार की खबरें, आपके फोन पर&rdquo;</strong> &mdash; Mobile broadsheet launch creative</sub>
    </td>
    <td width="33%" align="center">
      <a href="docs/assets/marketing/poster-read-before-forward.webp">
        <img src="docs/assets/marketing/poster-read-before-forward.webp" alt="Read Before You Forward Fact-Check Campaign" width="100%" />
      </a>
      <br />
      <sub><strong>&ldquo;फॉरवर्ड करने से पहले पढ़ें&rdquo;</strong> &mdash; Fact-first journalism campaign</sub>
    </td>
    <td width="34%" align="center">
      <a href="docs/assets/marketing/poster-ground-reporting.webp">
        <img src="docs/assets/marketing/poster-ground-reporting.webp" alt="Local Ground Reporting Vermilion Poster" width="100%" />
      </a>
      <br />
      <sub><strong>&ldquo;आपके इलाके में क्या हुआ?&rdquo;</strong> &mdash; District &amp; rural beat spotlight</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="docs/assets/marketing/poster-chai-headlines.webp">
        <img src="docs/assets/marketing/poster-chai-headlines.webp" alt="Chai and Headlines Morning Read" width="85%" />
      </a>
      <br />
      <sub><strong>&ldquo;चाय बनी? आज की खबरें पढ़ीं?&rdquo;</strong> &mdash; Morning reader engagement campaign</sub>
    </td>
    <td width="50%" align="center">
      <a href="docs/assets/marketing/poster-parliament-to-stadium.webp">
        <img src="docs/assets/marketing/poster-parliament-to-stadium.webp" alt="From Parliament to the Stadium" width="85%" />
      </a>
      <br />
      <sub><strong>&ldquo;सदन से स्टेडियम तक&rdquo;</strong> &mdash; Politics, policy &amp; sports coverage creative</sub>
    </td>
  </tr>
</table>

### 6.4 Instagram Stories & Vertical Awareness Series (`9:16`)

<table>
  <tr>
    <td width="33%" align="center">
      <a href="docs/assets/marketing/story-bihar-everywhere.webp">
        <img src="docs/assets/marketing/story-bihar-everywhere.webp" alt="Bihar News Wherever You Are — Instagram Story" width="100%" />
      </a>
      <br />
      <sub><strong>Bihar Edition Story:</strong> &ldquo;बिहार की खबरें, आप जहाँ भी हों।&rdquo;</sub>
    </td>
    <td width="33%" align="center">
      <a href="docs/assets/marketing/story-audio-news-listen.webp">
        <img src="docs/assets/marketing/story-audio-news-listen.webp" alt="Audio News TTS Story" width="100%" />
      </a>
      <br />
      <sub><strong>Audio Reader Campaign:</strong> &ldquo;पढ़ने का वक्त नहीं? खबर सुनिए।&rdquo;</sub>
    </td>
    <td width="34%" align="center">
      <a href="docs/assets/marketing/story-sports-dispatch.webp">
        <img src="docs/assets/marketing/story-sports-dispatch.webp" alt="Sports Coverage Story" width="100%" />
      </a>
      <br />
      <sub><strong>Sports Beat Story:</strong> &ldquo;खेल की खबरें &mdash; मैदान से सीधे फोन पर।&rdquo;</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="docs/assets/marketing/story-morning-chai-mobile.webp">
        <img src="docs/assets/marketing/story-morning-chai-mobile.webp" alt="Morning Chai Mobile Broadsheet Story" width="68%" />
      </a>
      <br />
      <sub><strong>Daily Digest Story:</strong> Smartphone broadsheet on morning news table</sub>
    </td>
    <td width="50%" align="center">
      <a href="docs/assets/marketing/story-bihar-on-the-go.webp">
        <img src="docs/assets/marketing/story-bihar-on-the-go.webp" alt="Bihar On The Go Commuter Story" width="68%" />
      </a>
      <br />
      <sub><strong>Diaspora &amp; Commuter Story:</strong> &ldquo;घर से दूर हैं? बिहार की खबरें साथ रखें।&rdquo;</sub>
    </td>
  </tr>
</table>

---

## 7. Public-Facing News Platform Features

| Feature Area | Live Capabilities Verified on `dorecord.in` |
| :--- | :--- |
| **Bilingual Broadsheet (`EN` / `हिन्दी`)** | Seamless English and Hindi Devanagari switching, `Noto Sans Devanagari` optical weights (`400`/`500`/`600`), asymmetric desktop grids, and responsive mobile cards |
| **Breaking News Ticker** | Continuous right-to-left (`54s`) dark-contrast breaking ticker driven by live CMS entries with hover/touch pause |
| **Pan-India Coverage Map** | Geographic SVG political map of all **28 States &amp; 8 Union Territories**, searchable 36-region directory, and dedicated district hubs |
| **Web Stories &amp; Video Dispatches** | 9:16 swipeable Web Stories with unique cover/slide assets plus category-filterable Videos &amp; Reels using `youtube-nocookie.com` embeds |
| **Audio Narration &amp; Reading Controls** | Built-in Web Speech TTS article reader (`hi-IN` / `en-IN` auto-detect), Reading Settings modal (`Light` / `Dark` / `Reader` sepia), font sizing (`A−`/`A+`), and motion preference selector |
| **FAQ, Transparency &amp; Reader Portal** | 15-question bilingual `/faq` page, DPDP-aligned Privacy Policy, Terms of Use, Corrections Policy, Contact &amp; Grievance Desk, and optional bookmarked Reader Accounts |

---

## 8. Editorial & Content-Management Capabilities

*Described strictly at a safe product overview level without exposing private URLs or operational records.*

- **Role-Based Workspaces:** Structured permissions separating administrators, managers, editors/media leads, and contributing writers.
- **Pre-Publication Editorial Review Queue:** Submissions from writers requiring approval enter a moderated review queue with reviewer notes before going live.
- **Synchronized Layout & Page Editors:** Editorial teams manage homepage sections, breaking flashes, trending rankings, About Us, FAQ content, and legal policies directly in the CMS.
- **Direct Staff Creation & Pre-Configured Onboarding:** Administrators can create staff accounts or issue single-use invitation links with pre-assigned credentials when direct onboarding is needed.
- **Dynamic Recruitment Form Controls:** Authorized hiring leads can toggle visibility/requirements (`hidden | optional | required`) for `/apply-job` form fields directly from the Hiring Desk.

---

## 9. Writer, Manager & Recruitment Workflows

- **Public Recruitment Portal (`/apply-job`, `/apply-writer`, `/apply-manager`):** Conditional role-adapted application tracks (`Writer / Reporter` vs. `Manager`) supporting pan-India city/district input and custom beats.
- **2-Step Email OTP Application Flow:** Submitting the form validates fields + Turnstile challenge, holds a temporary server-side pending application, and transitions cleanly to a dedicated 6-digit OTP verification step (`120s` resend cooldown, `10m` expiry, reload-safe session continuity).
- **Applicant Status Portal:** Verified applicants sign in to track application status updates and desk messages or transition directly upon promotion.

---

## 10. Responsive Design, Branded Loading & GSAP Motion

<div align="center">
  <img src="assets/infographics/responsive-ecosystem.webp" alt="DoRecord Responsive Desktop, Mobile and Editorial Ecosystem" width="100%" />
</div>

- **Premium Branded Loading Experience:** Replaced generic text loaders with a warm eggshell-paper textured loading surface featuring the centered transparent animated **DoRecord** mark (`DoRecord-Transparent.gif`) and a thin red top progress hairline—only rendered during genuine async loads without delaying ready pages.
- **Disciplined Motion & Accessibility:** Public smooth scrolling (`Lenis`) and `GSAP ScrollTrigger` reveals run smoothly by default (`Full motion`), while Reading Settings preserves functional **System default** (honoring `prefers-reduced-motion: reduce`), **Full motion**, and **Reduced motion** toggles.
- **Verified Zero-Overflow Responsive Design:** Tested across `360px`, `393px`, `768px`, `1366px`, and `1440px` viewports.

---

## 11. Technology Stack

### Production Runtime & Cloud Infrastructure

<table>
  <tr>
    <td align="center" width="110"><img src="assets/technology/react.svg" width="32" alt="React" /><br /><strong>React 19</strong></td>
    <td align="center" width="110"><img src="assets/technology/typescript.svg" width="32" alt="TypeScript" /><br /><strong>TypeScript</strong></td>
    <td align="center" width="110"><img src="assets/technology/javascript.svg" width="32" alt="JavaScript" /><br /><strong>JavaScript</strong></td>
    <td align="center" width="110"><img src="assets/technology/vite.svg" width="32" alt="Vite" /><br /><strong>Vite 8</strong></td>
    <td align="center" width="110"><img src="assets/technology/tailwindcss.svg" width="32" alt="Tailwind CSS" /><br /><strong>Tailwind CSS</strong></td>
    <td align="center" width="110"><img src="assets/technology/gsap.svg" width="32" alt="GSAP" /><br /><strong>GSAP + Lenis</strong></td>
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

### Engineering, QA & AI Development Tools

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

---

## 12. High-Level System Architecture & Diagrams

### 12.1 Complete Edge Architecture

<div align="center">
  <img src="assets/diagrams/system-architecture.webp" alt="DoRecord Complete System Architecture" width="100%" />
</div>

```mermaid
flowchart TD
    subgraph Clients["Client Layer (Desktop & Mobile Browsers / PWA)"]
        PUB["Public Broadsheet Reader (React 19 + Tailwind + GSAP/Lenis)"]
        CMS["Role-Gated Editorial CMS (Protected Access)"]
    end

    subgraph Edge["Cloudflare Workers Edge Layer (dorecord.in)"]
        RED["Canonical 301 Redirect (www -> apex)"]
        SSR["SSR Metadata, Open Graph & JSON-LD Injector"]
        API["REST API Router (Auth, CSRF, Validation, Rate Limiting)"]
    end

    subgraph Data["Persistent Storage, Mail & Media"]
        D1["Cloudflare D1 (SQLite + FTS5 Search)"]
        IK["ImageKit Media Infrastructure (18 Canonical Folders)"]
        RES["Resend Verified Email OTP + Cloudflare Turnstile"]
    end

    PUB --> RED
    RED --> SSR
    PUB --> API
    CMS --> API
    API --> D1
    API --> IK
    API --> RES
    IK -->|WebP + Optional Corner Watermark| PUB
```

### 12.2 Editorial Publishing Workflow

<div align="center">
  <img src="assets/diagrams/editorial-workflow.webp" alt="DoRecord Editorial Publishing Workflow" width="100%" />
</div>

```mermaid
flowchart LR
    DRAFT["Author / Clean & Format"] --> REVIEW["Editorial Review Queue"]
    REVIEW --> LAYOUT["Layout & Placement Controls"]
    LAYOUT --> PUB["Publish Live (IST Logged)"]
    PUB --> LIVE["D1 Live Feed + SSR SEO + Public Broadsheet"]
```

---

## 13. Cloudflare Edge, Database & Media Architecture

<div align="center">
  <img src="assets/infographics/production-infrastructure.webp" alt="Cloudflare Workers, D1 and ImageKit Production Infrastructure" width="100%" />
</div>

### Conceptual D1 Data Model (High-Level Entity Overview)

```mermaid
erDiagram
    USERS ||--o{ ARTICLES : "authors"
    CATEGORIES ||--o{ ARTICLES : "classifies"
    ARTICLES ||--o{ ARTICLE_TRANSLATIONS : "localises_en_hi"
    ARTICLES ||--o{ ARTICLE_REVISIONS : "versions"
    MEDIA ||--o{ ARTICLES : "illustrates"
    SITE_PAGES ||--o{ SITE_PAGE_REVISIONS : "tracks_drafts"
    JOB_POSTS ||--o{ JOB_APPLICATIONS : "receives"
    READER_ACCOUNTS ||--o{ READER_BOOKMARKS : "saves"
```

### ImageKit Media Pipeline

<div align="center">
  <img src="assets/diagrams/media-pipeline.webp" alt="DoRecord ImageKit Media Infrastructure" width="100%" />
</div>

---

## 14. Authentication & Security Overview

- **Session & Password Hardening:** `HttpOnly; SameSite=Lax` cookies, CSRF header &amp; origin validation, PBKDF2-SHA256 password hashing with automatic legacy upgrade, and server-side session revocation.
- **OTP & Bot Mitigations:** Persistent 6-digit HMAC email OTP flows delivered through **Resend** (`auth.dorecord.in`) with cooldown/lockout limits, paired with **Cloudflare Turnstile** verification on public signup, login, contact, and application routes.
- **Strict Content Security Policy (CSP):** Explicit allowlists for first-party scripts, Turnstile, Cloudflare Web Analytics (`static.cloudflareinsights.com` / `cloudflareinsights.com`), ImageKit media, and `youtube-nocookie.com` frames without wildcard script origins.

---

## 15. Performance, PWA & SEO Structured Data

- **Non-Disruptive PWA Updates:** Uses Workbox service workers with `registerType: 'prompt'` so updates never trigger unexpected mid-scroll page reloads on first-time or returning visits.
- **Search Engine Optimization & Structured Data (`https://dorecord.in`):**
  - Permanent `301` redirect from `www.dorecord.in` &rarr; `https://dorecord.in`.
  - Server-injected `<link rel="canonical">`, meta titles/descriptions, Open Graph cards, root `/favicon.ico`, and adaptive light/dark favicons.
  - `Organization` &amp; `WebSite` (`SearchAction`) JSON-LD on `/`; `NewsArticle` &amp; `BreadcrumbList` JSON-LD on articles (`/article/:slug` and `/news/:slug`).
  - Dynamic `/sitemap.xml`, Google News `/news-sitemap.xml`, `/rss.xml`, and strict `/robots.txt` + `X-Robots-Tag: noindex, nofollow` isolation on authentication and private workspace routes.

---

## 16. Testing & Quality Assurance Results

<div align="center">
  <img src="assets/diagrams/engineering-workflow.webp" alt="Engineering and QA Lifecycle" width="100%" />
</div>

| Verification Layer | Result | Details |
| :--- | :---: | :--- |
| **Shared Pure-Logic Unit Tests** | **64 / 64 Passed** | Layout resolver, bilingual dedupe, India catalog, typography, watermarking, motion guards, and site page sanitization |
| **Frontend &amp; Worker TypeScript** | **Passed (0 Errors)** | Clean compilation across React client and Cloudflare Worker bundles |
| **Worker + Local D1 Integration Suite** | **Passed** | Auth/CSRF, RBAC, 2-step job OTP, review badge parity, preset invites, direct add, dynamic forms, and strict CSP |
| **Live Production SEO &amp; Redirect Check** | **Passed** | Verified `www` &rarr; apex `301` redirect, sitemaps, schemas, `noindex` headers, and zero console errors on live `https://dorecord.in` |
| **Headless Chrome Responsive Matrix** | **Passed** | Verified `360px`, `393px`, `768px`, `1366px`, and `1440px` layouts, scroll stability, India map clicks, `/videos`, `/faq`, and Admin GSAP transitions |

*Note: Google Search Console indexing and third-party external-inbox OTP visual confirmation depend on owner-operated external consoles rather than automated engineering tools.*

---

## 17. Repository Map & Showcase Documentation

| Document | Contents &amp; Scope |
| :--- | :--- |
| [`README.md`](README.md) | Master showcase overview, live production previews, marketing designs, architecture &amp; credits |
| [`NOTICE.md`](NOTICE.md) | Proprietary software copyright notice and public showcase boundaries |
| [`docs/SCREENSHOT_GALLERY.md`](docs/SCREENSHOT_GALLERY.md) | Additional sanitised CMS module captures and responsive gallery |
| [`docs/PRODUCT_OVERVIEW.md`](docs/PRODUCT_OVERVIEW.md) | Bilingual broadsheet scope and editorial CMS value proposition |
| [`docs/FEATURES.md`](docs/FEATURES.md) | Detailed breakdown of public reading and editorial workflows |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Cloudflare Workers edge topology, D1 persistence, and motion architecture |
| [`docs/EDITORIAL_WORKFLOW.md`](docs/EDITORIAL_WORKFLOW.md) | Drafting, editorial review queue, and publishing lifecycle |
| [`docs/MEDIA_INFRASTRUCTURE.md`](docs/MEDIA_INFRASTRUCTURE.md) | 18-folder ImageKit pipeline and toggleable transparent watermark |
| [`docs/TECHNOLOGY_STACK.md`](docs/TECHNOLOGY_STACK.md) | Production runtime stack and engineering tooling |
| [`docs/QUALITY_ASSURANCE.md`](docs/QUALITY_ASSURANCE.md) | Automated unit, integration, and browser QA methodology |
| [`docs/SECURITY_OVERVIEW.md`](docs/SECURITY_OVERVIEW.md) | Session hardening, Turnstile, OTP, and CSP overview |
| [`docs/COMMERCIAL_AVAILABILITY.md`](docs/COMMERCIAL_AVAILABILITY.md) | Custom editorial news platform engineering scope |

---

## 18. Source Code Availability & Commercial Scope

**This public repository is strictly a documentation, architecture, and creative portfolio showcase.**

- **Private Source Code:** Application source code, private administrative workflows, D1 migrations, and deployment scripts are maintained separately in a **private repository** (`pranavsahu005/do-record-news-cms`).
- **Proprietary Notice:** No open-source license is granted for the DoRecord application code or brand designs. See [NOTICE.md](NOTICE.md).
- **Commercial Engagements:** Custom bilingual digital news platforms, editorial CMS suites, and edge media pipelines engineered by **Hexatom** and **Aronar AI** are available for bespoke client builds ([Commercial Availability](docs/COMMERCIAL_AVAILABILITY.md)).

---

<a name="19-contact--professional-profiles"></a>

## 19. Contact & Professional Profiles

### Project Contributors

| Contributor | GitHub | Role |
| :--- | :--- | :--- |
| **Pranav Raj Sahu** | <img src="assets/technology/github.svg" width="15" alt="" /> [pranavsahu005](https://github.com/pranavsahu005) | Lead Systems Architect &amp; Full-Stack Engineer |
| **Saif Alam** | <img src="assets/technology/github.svg" width="15" alt="" /> [Saif7033](https://github.com/Saif7033) | Backend Development &amp; Project Coordination |

### Ecosystem Attribution

| Agency / Initiative | Official Website / Reference | Contribution |
| :--- | :--- | :--- |
| **Hexatom** | [hexatom-org.vercel.app](https://hexatom-org.vercel.app/) &bull; [Hexatom Portfolio](https://hexatom.imaginefuture1-7.workers.dev/) | Technology Architecture, UI/UX &amp; Platform Delivery |
| **Aronar AI** | [aronar-ai.vercel.app](https://aronar-ai.vercel.app/) | AI Engineering &amp; Automated Workflow R&amp;D |
| **Pranav Sahu Links** | [Portfolio](https://pranav005-portfolio.netlify.app/) &bull; [LinkedIn](https://www.linkedin.com/in/pranav-sahu-bb86b8234) &bull; [Devpost](https://devpost.com/pranavsahu005) | Engineering Lead Channels |

### Official News Publication Website & Contact

- **Official Website:** **[https://dorecord.in](https://dorecord.in)**
- **Editorial &amp; Reader Support:** `hey@dorecord.in`

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/dorecord-logo-dark-theme.webp" />
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/dorecord-logo-light-theme.webp" />
    <img src="assets/branding/dorecord-logo-light-theme.webp" alt="Do Record" height="36" />
  </picture>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/hexatom-logo-dark-theme.webp" />
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/hexatom-logo-light-theme.webp" />
    <img src="assets/branding/hexatom-logo-light-theme.webp" alt="Hexatom" height="34" />
  </picture>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/aronar-logo-dark-theme.webp" />
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/aronar-logo-light-theme.webp" />
    <img src="assets/branding/aronar-logo-light-theme.webp" alt="Aronar AI" height="34" />
  </picture>
  <br /><br />
  <strong>Engineered by Hexatom &amp; Aronar AI &bull; Live at <a href="https://dorecord.in">https://dorecord.in</a></strong>
</div>
