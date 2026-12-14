# Technology Stack & Engineering Tooling

[Back to Showcase Overview](../README.md) · [Technical Architecture](ARCHITECTURE.md) · [Engineering Workflow](ENGINEERING_WORKFLOW.md)

DoRecord separates **Production Runtime Dependencies** from **Engineering & AI Development Tools** so clients and technical reviewers have an accurate view of what runs in production versus what accelerated build, design, and testing workflows.

---

## 1. Production Runtime & Cloud Infrastructure

These verified technologies execute directly inside the deployed web application, serverless edge backend, database, and media CDN:

| Technology | Icon | Layer | Purpose in Live Product |
| :--- | :---: | :--- | :--- |
| **React 19** | <img src="../assets/technology/react.svg" width="24" alt="React"/> | Frontend UI | Component architecture across broadsheet reader routes and CMS workspaces |
| **TypeScript** | <img src="../assets/technology/typescript.svg" width="24" alt="TypeScript"/> | Language | End-to-end static type safety across shared contracts, SPA UI, and Workers backend |
| **JavaScript (ES)** | <img src="../assets/technology/javascript.svg" width="24" alt="JavaScript"/> | Runtime | Browser DOM execution, motion choreography, and progressive web runtime |
| **Vite** | <img src="../assets/technology/vite.svg" width="24" alt="Vite"/> | Build & PWA | Production bundle generation, code splitting, and Workbox Service Worker build |
| **Tailwind CSS** | <img src="../assets/technology/tailwindcss.svg" width="24" alt="Tailwind CSS"/> | Styling | Editorial design tokens, responsive layout grid, Light and Dark mode styling |
| **GSAP + Lenis + Embla** | <img src="../assets/technology/gsap.svg" width="24" alt="GSAP"/> | Motion & Sliders | Public scroll reveal choreography, unified animation clock, and touch-safe carousels |
| **Cloudflare Workers** | <img src="../assets/technology/cloudflare-workers.svg" width="24" alt="Cloudflare Workers"/> | Edge Backend | Serverless REST request handling, auth verification, SSR SEO meta, scheduled crons |
| **Cloudflare D1** | <img src="../assets/technology/cloudflare-d1.svg" width="24" alt="Cloudflare D1"/> | Database | Edge SQLite relational storage for articles, layouts, CMS pages, media, and roles |
| **ImageKit** | <img src="../assets/technology/imagekit.svg" width="24" alt="ImageKit"/> | Media CDN | Categorised media storage, WebP optimization, responsive delivery, transparent watermark |
| **Cloudflare CDN & DNS** | <img src="../assets/technology/cloudflare.svg" width="24" alt="Cloudflare"/> | Network & Edge | Global asset delivery, SSL/TLS encryption, domain routing, security headers |
| **Node.js** | <img src="../assets/technology/nodejs.svg" width="24" alt="Node.js"/> | Build & Tooling | Build scripts, test runners, schema migration automation, and verification tooling |

> **Runtime Note:** Third-party AI coding platforms listed below are **development, prototyping, and engineering workflow tools only** — they are not integrated into live automated news generation inside the public DoRecord production application. (An optional search assistant widget stays disabled by default and operates strictly on deterministic database matching when explicitly enabled.)

---

## 2. Engineering, Testing & Development Tools

| Tool | Icon | Role in Engineering Delivery |
| :--- | :---: | :--- |
| **Git** | <img src="../assets/technology/git.svg" width="24" alt="Git"/> | Branching, change auditing, and disciplined release versioning |
| **GitHub** | <img src="../assets/technology/github.svg" width="24" alt="GitHub"/> | Private source development repository and public showcase publication |
| **VS Code** | <img src="../assets/technology/vscode.svg" width="24" alt="VS Code"/> | Primary TypeScript, Worker, and UI development IDE |
| **Playwright** | <img src="../assets/technology/playwright.svg" width="24" alt="Playwright"/> | Headless browser verification across desktop and mobile viewports |
| **Google Chrome DevTools** | <img src="../assets/technology/chrome.svg" width="24" alt="Chrome"/> | Network, layout, console, and responsive inspection |
| **OpenCode** | <img src="../assets/technology/opencode.svg" width="24" alt="OpenCode"/> | Terminal AI coding agent for repository refactoring and verification |
| **Google Antigravity** | <img src="../assets/technology/google-antigravity.svg" width="24" alt="Google Antigravity"/> | Multi-step engineering debugging, browser inspection, and verification workspace |
| **Google AI Studio & Gemini** | <img src="../assets/technology/gemini.svg" width="24" alt="Gemini"/> | Rapid requirement synthesis, architectural analysis, and editorial flow review |
| **Claude** | <img src="../assets/technology/claude.svg" width="24" alt="Claude"/> | Code review assistance, specification auditing, and edge-case reasoning |
| **ChatGPT & GPT Astra Pro** | <img src="../assets/technology/chatgpt.svg" width="24" alt="ChatGPT"/> | Engineering planning support, technical review, and documentation drafting |
| **Base44** | <img src="../assets/technology/base44.svg" width="24" alt="Base44"/> | UX interaction pattern reference during Admin Web Wireframe & Bulk Upload simplification |

---

## 3. Design, Prototyping & UX Research

- **Editorial Broadsheet UI/UX Research:** Structured broadsheet hierarchy balancing fast scanability with glare-free reading comfort in both Light and Dark themes.
- **Bilingual Devanagari Ergonomics:** Weight-tuned Devanagari font pairings and clipping-safe line heights so Hindi headlines retain natural matra breathing room on compact viewports.
- **CMS Workflow Simplification:** Reference benchmarking of grid wireframe and multi-entry editorial import patterns to eliminate manual JSON/URL handling for newsroom operators.

*No official partnership, sponsorship, or certification is claimed from any technology vendor shown above.*
