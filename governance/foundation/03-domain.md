# Ugarit Web Ecosystem — Bounded Contexts & Domain Ownership Map

> **Governance Rule:** Every database table, Eloquent model, migration, factory, seeder, and operational capability belongs to exactly **one** owning Artifact. No root `database/` or monolithic `app/` ownership is permitted.

---

## Core Artifact Domain Map

| Artifact | Bounded Context | Owns Tables | Primary Dependencies (`$requires`) |
| :--- | :--- | :--- | :--- |
| **`artifacts/i18n`** | Internationalization & Language Catalog | `languages`, `language_translations` | None |
| **`artifacts/l10n`** | Regional Localization, Locale Resolution & Language File Overrides | `locales`, `locale_translations` | `i18n.languages` |
| **`artifacts/geography`** | Geospatial & Administrative Hierarchy | `countries`, `governorates`, `cities`, `districts`, `locations` (+ translations) | `i18n.translations` |
| **`artifacts/users`** | User Accounts, Sessions & Password Reset Tokens | `users`, `sessions`, `password_reset_tokens` | None |
| **`artifacts/cache`** | Caching & Distributed Atomic Locks | `cache`, `cache_locks` | None |
| **`artifacts/queues`** | Asynchronous Background Processing & Job Queues | `jobs`, `job_batches`, `failed_jobs` | None |

---

## Boundary Rules

1. **Heritage Engine vs. Artifact Ownership:**
   - `Heritage\Cache` and `Heritage\Queue` provide the low-level runtime drivers and execution mechanics.
   - `artifacts/cache` and `artifacts/queues` own database schemas, inspection/flush/retry capabilities, authorization policies, and operational endpoints.
2. **No Cross-Artifact Table Mutation:**
   - An artifact must never write directly to another artifact's tables via `DB::table()` or foreign Eloquent models; cross-domain coordination occurs exclusively via `Capabilities`, `Features`, and `Parcels`.
