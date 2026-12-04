# ADR-0002: Heritage Engine vs. Artifact Ownership & Root `database/` Elimination

- **Status:** Accepted
- **Date:** 2026-12-03
- **Author:** Muath R Abu Ouda (`@muathrabuouda`)
- **Scope:** `ugarit-web`

## Context

Having a root `database/` folder containing mixed migrations (`users`, `sessions`, `cache`, `jobs`), duplicate factories (`UserFactory`), and manual root seeders (`DatabaseSeeder`, `AppSeeder`) violated ADA's single-owner domain boundary and caused migration duplication bugs.

## Decision

1. **`Heritage\*` (`ugarit/framework`)** provides low-level runtime engines (`CacheManager`, `QueueManager`, `Worker`, `Migrator`, `SeedCommand`).
2. **Domain Artifacts (`artifacts/*`)** exclusively own database schemas, factories, seeders, and management capabilities:
   - `artifacts/users` owns `users`, `sessions`, `password_reset_tokens`.
   - `artifacts/cache` owns `cache`, `cache_locks` (Caching & Distributed Atomic Locks).
   - `artifacts/queues` owns `jobs`, `job_batches`, `failed_jobs` (Asynchronous Processing & Queues).
3. **Auto-Topological Seeding:** Upgrade `SeedCommand` in `ugarit/framework` to auto-discover enabled artifact seeders ordered topologically by `art.php`'s `$requires`.
4. **Runtime SQLite Path:** Relocate SQLite database storage to `storage/database/database.sqlite` and delete the root `database/` folder completely.

## Consequences

- Zero database tables or factories exist outside `artifacts/`.
- `artifacts/cache` and `artifacts/queues` are ready out-of-the-box for Panel monitoring and management capabilities.
