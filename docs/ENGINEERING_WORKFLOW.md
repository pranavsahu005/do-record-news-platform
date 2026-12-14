# Engineering & AI-Assisted Development Workflow

[Back to Showcase Overview](../README.md) · [Technology Stack](TECHNOLOGY_STACK.md) · [Quality Assurance](QUALITY_ASSURANCE.md)

---

## 1. End-to-End Engineering Process

Every stage of the DoRecord platform moved through an auditable sequence from editorial domain requirements to verified production deployment:

<div align="center">
  <img src="../assets/diagrams/engineering-workflow.webp" alt="Hexatom and Aronar AI Engineering Workflow" width="100%" />
</div>

```mermaid
flowchart LR
    Req["1. Requirements"] --> Res["2. Product Research"]
    Res --> UX["3. UI/UX Design"]
    UX --> AI["4. AI-Assisted Engineering"]
    AI --> Imp["5. Implementation"]
    Imp --> QA["6. Testing & Typecheck"]
    QA --> Dep["7. Edge Deployment"]
    Dep --> Ver["8. Browser Verification"]
```

---

## 2. How Hexatom & Aronar AI Execute Delivery

1. **Requirements & Editorial Mapping:** Identify real newsroom pain points — homepage curation delays, inconsistent image watermarks, mixed English/Hindi readability, and developer bottlenecks on simple page text updates.
2. **Product & Interaction Research:** Benchmark visual wireframe managers, clean bulk upload workspaces, and broadsheet reading interfaces before writing code.
3. **UI/UX Design System:** Establish Light/Dark editorial tokens, mobile-first navigation ergonomics, and six logical CMS workspaces instead of cluttered nested forms.
4. **AI-Assisted Engineering:** Use specialised AI coding and reasoning tools strictly as engineering accelerators under human technical leadership, schema constraints, and explicit acceptance criteria.
5. **Typed Full-Stack Implementation:** Build shared domain contracts once in TypeScript so validation, formatting, media folder resolution, and layout engines remain consistent across client and serverless Worker runtimes.
6. **Automated Quality Gates:** Enforce TypeScript checking across client and Worker targets, unit test suites covering pure domain logic, and end-to-end integration tests against a real local D1 SQL runtime.
7. **Production Edge Deployment & Audit:** Deploy verified bundles to Cloudflare Workers, inspect live responses in headless desktop and mobile browsers, and explicitly separate automated browser passes from owner physical-device verification.
