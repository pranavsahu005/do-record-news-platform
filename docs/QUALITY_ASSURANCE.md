# Quality Assurance & Verification Evidence

[Back to Showcase Overview](../README.md) · [Engineering Workflow](ENGINEERING_WORKFLOW.md) · [Security Overview](SECURITY_OVERVIEW.md)

This page summarises verified engineering checks executed against the current production release state, clearly distinguishing automated test coverage from real-device client acceptance.

---

## 1. Verified Automated Checks

| Verification Layer | Result | Scope Covered |
| :--- | :---: | :--- |
| **Shared Domain Unit Tests** | **56 / 56 Passed** | Bilingual slug transliteration, IST date boundaries, layout resolution & deduplication, deterministic news text formatting/cleaning, ImageKit folder classification, centralised transparent watermark rules, motion preference guards, and HTML/script sanitization |
| **Frontend & Shared TypeScript** | **Passed (0 Errors)** | Strict compilation across public broadsheet components, carousels, admin workspaces, and shared contracts |
| **Cloudflare Workers TypeScript** | **Passed (0 Errors)** | Strict compilation across edge handlers, media infrastructure service, cron schedules, and authentication guards |
| **Worker + D1 Integration Suite** | **Passed** | Health diagnostics, editorial CRUD lifecycle, draft/live layout optimistic locking, upload-intent -> finalize -> reference-checked deletion, RBAC enforcement, recruitment flows, and password recovery |
| **Media Infrastructure Audit** | **Completed** | 18 canonical ImageKit folders provisioned; existing editorial, about, category, SEO, and team assets organised cleanly; transparent corner watermark transformation applied across editorial cards without duplicate overlay chains |
| **Production Browser Audit (Headless Chromium)** | **Passed** | Verified desktop (`1366px`–`1440px`) and mobile (`390px`) rendering across homepage, article reader, Sports category desk, Web Stories, About Us team/gallery, Light & Dark modes, and zero broken eager images |

---

## 2. Verification Scope Boundary

- **What Automated Verification Proves:** Code logic correctness, TypeScript integrity, D1 relational consistency, serverless HTTP contracts, desktop and mobile layout stability without horizontal overflow, and verified ImageKit watermark URL rendering inside headless Chromium.
- **Pending Owner Physical-Device Acceptance:** Real-world interactive confirmation by the project owner on physical Windows PC and mobile handsets (covering personal hardware smooth motion perception, contrast over varied photography, and live touch publishing workflows) remains tracked explicitly as pending final client sign-off rather than assumed from headless runs.
