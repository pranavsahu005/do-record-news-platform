# Security & Access Control Overview

[Back to Showcase Overview](../README.md) · [Technical Architecture](ARCHITECTURE.md) · [Media Infrastructure](MEDIA_INFRASTRUCTURE.md)

DoRecord separates public readership from editorial operations through server-enforced authentication, isolated role workspaces, and server-side media governance.

---

## 1. Architectural Security Controls

- **Server-Side Credential & Secret Isolation:** ImageKit private keys, session signing secrets, and infrastructure tokens reside exclusively within encrypted server environment bindings and never enter frontend bundles or public documentation.
- **Password & Session Hygiene:** Staff authentication uses salted key-derivation hashing paired with `HttpOnly` session cookies, strict CSRF protections, and return-path validation to prevent open redirects.
- **Role-Based Access Control (RBAC):** Editorial and operational permissions are enforced at the serverless API tier across staff roles (`Super Admin`, `Manager`, `Editor`, `Journalist`) and separate `Applicant` accounts, ensuring direct access checks cannot be bypassed via client routing.
- **Single-Use Emergency Recovery Support:** Administrative recovery workflows use hashed, single-use emergency codes rather than plaintext credentials.
- **Safe Content & Upload Handling:** Article bodies use structured JSON content blocks with script/event sanitization rather than unsanitized raw HTML execution, embeds restrict strictly to allowlisted media hosts, and media uploads undergo MIME, dimension, and file-size validation before storage.
- **Protected Admin Caching:** Administrative responses explicitly avoid unintended public edge caching so logged-out sessions cannot expose stale protected screens through browser history.

> **Disclosure Boundary:** Exact security header payloads, endpoint URIs, table schemas, token formats, and recovery mechanics are documented only internally for platform maintainers and are excluded from this public showcase.
