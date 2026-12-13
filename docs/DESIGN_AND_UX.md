# Design System & UX Principles

[Back to Showcase Overview](../README.md) · [Features & Roadmap](FEATURES_AND_ROADMAP.md) · [Architecture & Database Plan](ARCHITECTURE_AND_DATABASE.md)

---

## 1. Editorial Broadsheet Color Tokens

Do Record pairs classic newspaper hierarchy with a calm, glare-free reading surface across Light and Dark modes:

| Token | Light Mode | Dark Mode | Role |
| :--- | :---: | :---: | :--- |
| **Canvas** | `#FAF9F6` | `#0B0C0E` | Warm newsprint / deep obsidian page background |
| **Surface** | `#F0EEE9` | `#15171A` | Soft stone / elevated slate cards and callouts |
| **Border** | `#D6D0C2` | `#26282E` | Hairline broadsheet rules and structural dividers |
| **Ink** | `#1F1F23` | `#F0EEE9` | Primary charcoal / warm off-white reading text |
| **Pomegranate / Crimson** | `#B91C1C` / `#9E1B32` | `#E5484D` | Breaking news signals, primary CTAs, active tabs |
| **Barbera** | `#5C1628` | `#5C1628` | Masthead depth, footer surfaces, editorial bars |
| **Slate Sky** | `#97C2EC` | `#6FA3D6` | Weather/AQI chips, regional badges, focus rings |

---

## 2. Bilingual Devanagari Typography Ergonomics

- **Controlled Devanagari Weights:** `Noto Sans Devanagari` is loaded and applied strictly at weights `400`, `500`, and `600` (never `700+`) so Hindi glyphs stay crisp and uncrowded on mobile screens.
- **Matra-Safe Line Heights:** Headlines use `1.45+` line-height and article body copy uses `1.75–1.78`, with vertical clip-mask bleed padding on animated headings so upper and lower matras never clip.
- **English & Tabular Pairing:** `Newsreader` serif for English editorial headlines paired with `Plus Jakarta Sans` for UI controls and `IBM Plex Mono` (`tabular-nums`) for rankings and timestamps.

---

## 3. Motion & Accessibility Invariants

- **Public-Only Smooth Scroll:** Lenis smooth scrolling runs strictly on public reader routes (synced to a single `gsap.ticker` clock alongside `ScrollTrigger` and the curved visual carousel, with `syncTouch: false` preserving natural mobile touch scrolling) and is bypassed on `/admin`, `/manager`, `/journalist`, `/applicant`, and `/login`.
- **Scroll-Safe Layout Clipping:** Uses `overflow-x: clip` on `.public-shell-clip` rather than `overflow-x: hidden` on `html`/`body`, preserving `position: sticky` and GSAP `ScrollTrigger`.
- **Authoritative Motion Preferences:** Respects OS `prefers-reduced-motion: reduce` in `auto` mode while supporting explicit persisted user overrides (`normal` / `reduced` / `auto` via the navigation drawer toggle or `?motion=` query parameter, including `respectReducedMotion: false` on Lenis when `normal` is selected).
