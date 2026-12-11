# Design System & UX Principles

## Editorial Broadsheet Aesthetic

Do Record pairs classic Indian newspaper hierarchy with a calm, modern reading surface designed for both national and regional editions:

- **Warm Newsprint Canvas (Light):** `#FAF9F6` background with `#F0EEE9` soft stone surfaces, `#D6D0C2` hairline rules, and `#1F1F23` charcoal ink (avoiding harsh `#000000`).
- **Architectural Obsidian (Dark):** `#0B0C0E` canvas with `#15171A` elevated card surfaces and `#F0EEE9` warm off-white text.
- **Editorial Accents:** Pomegranate / Crimson (`#B91C1C` / `#9E1B32`) for breaking signals and primary actions, Barbera (`#5C1628`) for masthead depth, and Slate Sky (`#97C2EC`) for weather/data chips.

## Bilingual Devanagari Ergonomics

- **No Over-Bold Hindi:** `Noto Sans Devanagari` is strictly kept at weights `400`, `500`, and `600` (never `700+`) to keep Devanagari glyphs clean and legible on mobile screens.
- **Generous Line-Height & Matra Clearance:** Headlines use `1.45+` line-height and article body copy uses `1.75–1.78` so upper and lower matras never collide or clip.
- **English Pairing:** `Newsreader` editorial serif for headlines paired with `Plus Jakarta Sans` and `IBM Plex Mono` (tabular numbers for rankings and timestamps).

## Motion & Accessibility

- **Public-Only Smooth Scroll:** Lenis smooth scrolling runs strictly on public reader routes and is bypassed on `/admin`, `/manager`, `/journalist`, `/applicant`, and `/login` for instant native form/table responsiveness.
- **Reduced Motion Compliance:** `prefers-reduced-motion: reduce` disables Lenis and GSAP animations automatically.
