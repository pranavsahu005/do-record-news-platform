# Editorial & Publishing Workflows

[Back to Showcase Overview](../README.md) · [Platform Capabilities](FEATURES.md) · [Media Infrastructure](MEDIA_INFRASTRUCTURE.md)

---

## 1. End-to-End Editorial Publishing Workflow

<div align="center">
  <img src="../assets/diagrams/editorial-workflow.webp" alt="DoRecord Editorial Publishing Workflow" width="100%" />
</div>

```mermaid
flowchart LR
    Create["Content Creation<br/>(Composer / Clean & Format / Bulk Import)"] --> Edit["Editorial Management<br/>(Taxonomy, Regions, Media & Translations)"]
    Edit --> Review["Publishing Controls<br/>(Draft, Review, Scheduled or Immediate Publish)"]
    Review --> Store["Cloudflare D1 Database<br/>(Live Story + Revision Snapshot)"]
    Store --> Layout["Homepage Assignment<br/>(Visual Studio / Sections / Web Wireframe)"]
    Layout --> Public["Public News Website & Readers<br/>(Broadsheet, Web Stories, Search & RSS)"]
```

---

## 2. Structured Authoring & Content Cleaning Tools

### Rich Composer & Bulk Workspace
- **Structured Content Blocks:** Stories store semantic blocks (paragraphs, subheadings, pull quotes, bullet lists, inline photography, gallery sets, and allowlisted social/video embeds), protecting readers against raw HTML injection bugs while ensuring consistent typography across devices.
- **Multi-Article Bulk Upload:** Editorial desks preparing morning or regional editions can compose, duplicate, import JSON/text drafts, attach covers via Upload or Media Library, and batch-save all stories safely as drafts before explicit multi-article publication.

### Deterministic News Cleaner & Formatter (`Clean & Format News`)
- Designed for editors pasting draft copy formatted with excessive asterisks, Markdown heading symbols, conversational AI preambles/closings, decorative dividers, or structural JSON arrays.
- Extracts identifiable headlines, summaries, and clean body paragraphs deterministically using local parsing rules (without sending editorial copy to paid external AI APIs or inventing facts, quotes, or statistics), sanitizes unsafe scripts, preserves Hindi and English scripts, and presents a reviewable preview before applying edits.

---

## 3. Three Synchronized Homepage Layout Modes

All layout edits inside the Website Editor operate against one shared layout state so changes remain 100% consistent across desktop and mobile readers:

1. **Visual Studio:** Click-to-edit live preview canvas with inspector controls for masthead labels, tickers, section themes, and carousels.
2. **Placement Room / Sections:** Focused slot control for featured articles, breaking tickers, and section visibility.
3. **Web Wireframe:** Clean numbered grid (`01`, `02`, `04.1`, `04.2`, ...) mirroring the public homepage structure so any operator can replace, reorder, remove from position (without deleting the story), or fill slots with a single click.

Draft layout updates remain isolated until an authorised editor reviews the preview and triggers live publication.
