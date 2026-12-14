# Media Infrastructure & Watermark Pipeline

[Back to Showcase Overview](../README.md) · [Technical Architecture](ARCHITECTURE.md) · [Security Overview](SECURITY_OVERVIEW.md)

---

## 1. Automated End-to-End Media Pipeline

Administrators do not interact with cloud storage consoles, credentials, or raw file paths. Every image uploader across the CMS flows through one centralised ImageKit pipeline:

<div align="center">
  <img src="../assets/diagrams/media-pipeline.webp" alt="DoRecord Media Infrastructure Workflow" width="100%" />
</div>

```mermaid
flowchart LR
    Up["CMS Upload Trigger<br/>(Article, Story, Blog, Page, Banner)"] --> Val["Server Validation<br/>(File Type, Dimensions & Size Limits)"]
    Val --> WebP["Client & CDN Optimisation<br/>(Adaptive WebP Compression)"]
    WebP --> IK["Categorised ImageKit Storage<br/>(18 Structured Sub-Folders)"]
    IK --> WM["Centralised Watermark Engine<br/>(Transparent Brand Overlay + Aspect Lock)"]
    WM --> Edge["CDN Cached Delivery<br/>(Responsive Image Sizing on Public Site)"]
```

---

## 2. 18 Canonical ImageKit Media Categories

DoRecord organises visual assets into domain-specific folders under ImageKit rather than dumping files into an unindexed root bucket:

- **News & Editorial Core:** Articles, Thumbnails, Banners, Stories, Blogs, Videos, Categories, Photo Gallery
- **Corporate & Platform Pages:** About Us, Team Portraits, Authors, Website Pages
- **Operations & Growth:** Jobs, Careers, Advertisements, General Uploads
- **Identity & Discovery:** Brand Logos & Watermark Assets, SEO & Social Sharing Previews

Inside the CMS Media Library, newsroom photography (recent articles, Web Stories, blogs) takes visual priority over structural team portraits and system logos, backed by live usage tracking and safe zero-reference deletion.

---

## 3. Centralised Transparent Editorial Watermarking

To protect original journalism photography while preserving visual polish across varied card shapes (`16:9`, `16:10`, `4:3`, `9:16`):

- **Transparent Asset Overlays:** Uses DoRecord's lossless transparent RGBA watermark overlay (`~80%` opacity, scaled proportionally at `~7–9%` of image width within clean pixel bounds and padded cleanly from the bottom-right corner) with zero white box background or decorative container clutter.
- **Aspect-Ratio Locking Before Overlay:** Transformation rules enforce container-matched aspect ratio cropping *before* compositing the watermark layer so responsive cards and CSS `object-cover` containers never crop off the bottom-right mark on desktop, tablet, or mobile viewports.
- **Clean Exclusions:** Team portraits, brand identity logos, UI chrome, advertisements, and recruitment visuals are strictly excluded from editorial watermarking, and duplicate overlay chaining is automatically prevented.
