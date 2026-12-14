# Platform Capabilities — Verified Feature Catalog

[Back to Showcase Overview](../README.md) · [Product Overview](PRODUCT_OVERVIEW.md) · [Editorial Workflow](EDITORIAL_WORKFLOW.md)

Every capability listed below has been directly verified against the active production application codebase.

---

## 1. Public News Website Capabilities

- **Bilingual Broadsheet Homepage:** Structured multi-zone layout with top edition selector, live IST date and regional weather/AQI readout, category strip, breaking ticker bar, hero bento showcase, trending cards, vertical stories strip, videos/reels showcase, and regional hubs.
- **Categories & Regional News Desks:** Dynamic category classification and state/district filtering driven by persistent database taxonomy rather than static hardcoding.
- **Featured News & Automated Carousels:** Interactive hero spotlight slider, continuous breaking ticker strip, ranked Trending Now carousel, and curved-mask Visual Dispatches carousel supporting hover and touch interaction while respecting user motion preferences.
- **Article Reader & Accessibility Controls:** Clean long-form typography selector (font family, size step, display tint), bilingual English/Hindi browser speech narration (TTS) with speed/pitch controls, related reading, social sharing previews, bookmarks, and reader star ratings.
- **Web Stories (`9:16` Vertical Cards):** Mobile-first tap-through slide stories with overlay contrast management and language/region filters.
- **Blogs, Videos, Reels & Photo Gallery:** Dedicated multimedia hubs separating long-form blogs/explainers, editorial photo collections, and curated video/reel dispatches.
- **Search, Date Archive & Reader Account:** Instant keyword search, IST calendar date archive, saved stories list, reader opinion box, and optional reader account bookmark syncing.
- **SEO & Syndication:** Server-rendered article metadata, social Open Graph sharing cards, RSS feed, standard XML sitemap, and Google News sitemap support.
- **Recruitment & Careers Portal:** Public editorial job board and application workflow with status tracking dashboard.

---

## 2. Administrative CMS Capabilities

<div align="center">
  <img src="../assets/banners/showcase-admin-pair.webp" alt="Sanitised Administrative CMS Showcase" width="100%" />
</div>

- **Newsroom Dashboard & Calendar Desk:** Unified overview surfacing editorial KPIs, today's stories calendar, storage monitoring, and quick links to authoring and layout tools.
- **Article Creation, Cleaner & Bulk Upload:**
  - Rich block-based composer (paragraphs, headings, pull quotes, bullet lists, gallery images, safe media embeds, and HI/EN translation trigger).
  - Deterministic **Clean & Format News** utility converting AI-drafted markdown, JSON payloads, and multi-article imports into clean editorial copy without altering facts or inventing data.
  - Multi-article Bulk News Upload workspace supporting JSON/text import, per-entry editing, draft-first defaults, and image upload/library selection.
- **Website Editor (Visual Studio, Sections & Web Wireframe):**
  - Three synchronized layout modes sharing a single draft/live configuration: click-to-edit Visual Studio, structured Sections/Placement Room, and clean numbered **Web Wireframe** grid.
  - Inline text/heading/banner editing, empty-slot story assignment, drag/reorder controls, desktop/tablet/mobile previews, optimistic conflict protection, draft previewing, and publishing.
- **Website Page Management (`Manage Website Pages`):** Bilingual database-backed editor for public informational and legal pages (About Us, Contact, Privacy Policy, Terms of Use, Corrections Policy, Recruitment messaging, and navigation copy) with draft isolation and revision controls.
- **Media Library & Categorised Asset Picker:** Integrated **Upload Image**, **Select from Media Library**, and **Image URL** workflow across articles, Web Stories, blogs, galleries, banners, team cards, and visual carousels.
- **Categories, Regions & Navigation Control:** Manage bilingual categories, badge colors, visibility toggles, and regional editions directly from the CMS.
- **Web Stories, Blogs, Videos & Visual Carousel Managers:** Dedicated authoring controls for 9:16 vertical slides, blog explainers, video/reel metadata, and visual showcase slides.
- **Hiring Desk & Team Role Management:** Review candidate submissions, shortlist or update hiring status, promote selected reporters into editorial roles, and govern staff role permissions.
- **Backup Export & Guided Onboarding Tour:** Full editorial JSON/ZIP backup export and contextual non-intrusive step-by-step tour for newsroom onboarding.

---

## 3. Additional Platform & Admin Screenshots

<table>
  <tr>
    <td align="center" width="50%"><img src="../assets/screenshots/desktop/navigation-trending.webp" alt="Top Picks and Trending Carousel" /><br /><strong>Top Picks &amp; Trending Now Carousel</strong></td>
    <td align="center" width="50%"><img src="../assets/screenshots/desktop/blogs-multimedia.webp" alt="Blogs and Explainers Hub" /><br /><strong>Newsroom Blogs &amp; Explainers</strong></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="../assets/screenshots/desktop/about-us.webp" alt="About Us Page" /><br /><strong>About Us &amp; Editorial Identity</strong></td>
    <td align="center" width="50%"><img src="../assets/screenshots/desktop/careers.webp" alt="Careers Application Portal" /><br /><strong>Public Recruitment &amp; Careers Portal</strong></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="../assets/screenshots/admin-demo/admin-media-library.webp" alt="Media Library" /><br /><strong>Categorised ImageKit Media Library (Demo)</strong></td>
    <td align="center" width="50%"><img src="../assets/screenshots/admin-demo/admin-website-pages.webp" alt="Website Pages Editor" /><br /><strong>Website Pages Editor — D1 CMS (Demo)</strong></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="../assets/screenshots/admin-demo/admin-categories-regions.webp" alt="Categories and Regions" /><br /><strong>Categories &amp; Regional Editions (Demo)</strong></td>
    <td align="center" width="50%"><img src="../assets/screenshots/admin-demo/admin-recruitment.webp" alt="Hiring Desk" /><br /><strong>Editorial Hiring Desk (Demo)</strong></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="../assets/screenshots/admin-demo/admin-articles.webp" alt="Stories Management" /><br /><strong>Stories &amp; Publication Management (Demo)</strong></td>
    <td align="center" width="50%"><img src="../assets/screenshots/admin-demo/admin-webstories.webp" alt="Web Stories Studio" /><br /><strong>Web Stories Studio (Demo)</strong></td>
  </tr>
</table>
