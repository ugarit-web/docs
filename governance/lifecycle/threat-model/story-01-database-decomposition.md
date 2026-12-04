# Threat Model (STRIDE) — Story 1: Root `database/` Decomposition (`US-001`)

- **Story:** `US-001` — Move `cache`, `jobs`, `sessions`, `password_reset_tokens` into dedicated artifacts and relocate SQLite to `storage/database/database.sqlite`
- **Date:** 2026-12-03

| Threat Category | Risk | Mitigation |
| :--- | :--- | :--- |
| **Information Disclosure** | `storage/database/database.sqlite` accidentally exposed or committed to Git | Keep `storage/` outside `public/` webroot; add `storage/database/.gitignore` ignoring `*.sqlite` |
| **Tampering** | Unauthorized flushing of cache or retrying/deleting failed jobs once endpoints are added | Protect all future `artifacts/cache` and `artifacts/queues` capabilities with `#[Authorize]` policies |
| **Denial of Service** | Circular `$requires` dependencies in `art.php` causing infinite loop in topological `SeedCommand` | Detect cycles explicitly in topological sort and throw a deterministic exception |
| **Elevation of Privilege** | Exposure of `password_reset_tokens` or `sessions` records | Keep token/session tables strictly inside `artifacts/users` (and later `artifacts/authentication`) without public read endpoints |
