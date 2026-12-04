# Ugarit Web Ecosystem — Functional Specifications & Acceptance Criteria

> **Inherits From:** [`../../docs/foundation/01-brief.md`](../../docs/foundation/01-brief.md)  
> **Governance Policy:** `strict` — All acceptance criteria tables below must be cryptographically locked via `governance approve:spec "Muath R Abu Ouda"` prior to production release.

---

## Story 1: Decompose Root `database/` into Domain Artifacts (`US-001`)

**As a** Ugarit framework architect,  
**I want** every database migration, factory, and seeder to belong exclusively to its owning domain artifact (`users`, `cache`, `queues`, `i18n`, `l10n`, `geography`) and the SQLite runtime file to reside under `storage/database/database.sqlite`,  
**So that** the root `database/` directory is eliminated completely and `Heritage` engine concerns remain strictly separated from artifact ownership.

| ID | Scenario | Given | When | Then |
| :--- | :--- | :--- | :--- | :--- |
| AC-1.1 | Cache artifact ownership | A fresh `ugarit/ugarit` skeleton | `php scribe migrate` runs | `cache` and `cache_locks` tables are created exclusively by `artifacts/cache` |
| AC-1.2 | Queues artifact ownership | A fresh `ugarit/ugarit` skeleton | `php scribe migrate` runs | `jobs`, `job_batches`, and `failed_jobs` tables are created exclusively by `artifacts/queues` |
| AC-1.3 | Users sessions & tokens ownership | A fresh `ugarit/ugarit` skeleton | `php scribe migrate` runs | `users`, `sessions`, and `password_reset_tokens` tables are created exclusively by `artifacts/users` |
| AC-1.4 | Root `database/` elimination | The `ugarit/ugarit` repository root | Inspecting top-level directories | No `database/` directory exists; SQLite defaults to `storage/database/database.sqlite` |
| AC-1.5 | Topological artifact seeding | No root `DatabaseSeeder` exists | `php scribe migrate:fresh --seed --force` runs | `SeedCommand` auto-discovers enabled artifact seeders in `$requires` dependency order (`i18n` -> `l10n` -> `geography` -> `users`) and succeeds with exit code 0 |
| AC-1.6 | Test suite verification | After `database/` elimination | `php ./vendor/bin/pest` runs | All tests pass with zero warnings or regressions |

---

## Story 2: Release Standalone Backend Artifacts Decoupled from Frontend (`US-002`)

**As a** Ugarit ecosystem maintainer,  
**I want** each core domain artifact (`i18n`, `l10n`, `geography`, `users`, `cache`, `queues`) published as an independent Backend-only Composer package under `ugarit-artifacts/*`,  
**So that** any Ugarit application or starter kit can compose backend domains independently of its frontend stack.

| ID | Scenario | Given | When | Then |
| :--- | :--- | :--- | :--- | :--- |
| AC-2.1 | Zero frontend coupling | Any `ugarit-artifacts/*` repository | Auditing files and `composer.json` | Zero Vue, React, Svelte, Livewire, or hard Inertia dependencies exist |
| AC-2.2 | Strict ADA compliance | Any `ugarit-artifacts/*` repository | Auditing `src/` structure | Uses `Parcels`, `Capabilities`, `Features`, `Repositories`, `Policies`, `Outcomes` with zero legacy `DTOs/` or `Services/` |
| AC-2.3 | Packagist availability | Tagged `v1.00.00+` releases pushed | Installing via Composer | Every core artifact installs cleanly from Packagist under `ugarit-artifacts/*` |

---

## Story 3: Assemble Composable Vue Starter Kit (`US-003`)

**As a** Ugarit web developer choosing Vue,  
**I want** `ugarit new MyApp --vue` to install a composable multi-surface application (`apps/web`, `apps/panel`, `apps/auth`) backed by official `ugarit-artifacts/*` repositories and the Ugarit Design System,  
**So that** I start with production-grade ADA architecture without duplicated domain code.

| ID | Scenario | Given | When | Then |
| :--- | :--- | :--- | :--- | :--- |
| AC-3.1 | Multi-surface layout | Fresh `vue-starter-kit` project | Inspecting `apps/` and `resources/js/apps/` | Surfaces `web`, `panel`, and `auth` exist cleanly with zero root `app/` |
| AC-3.2 | Multi-branch sync | Updating `vue-starter-kit` | Checking branches | `main`, `teams`, `workos`, and `workos-teams` are synchronized and clean |
| AC-3.3 | Clean build & tests | Fresh `vue-starter-kit` project | Running `npm run build` and `php scribe test` | Both pass with zero errors and zero `[PLUGIN_TIMINGS]` warnings |

---

## Story 4: Assemble Composable React Starter Kit (`US-004`)

**As a** Ugarit web developer choosing React,  
**I want** `ugarit new MyApp --react` to reuse the exact same `ugarit-artifacts/*` backend packages paired with a React frontend layer,  
**So that** backend business logic is never duplicated across frontend frameworks.

| ID | Scenario | Given | When | Then |
| :--- | :--- | :--- | :--- | :--- |
| AC-4.1 | Backend reuse | Fresh `react-starter-kit` project | Auditing `composer.json` and `artifacts/` | Reuses identical `ugarit-artifacts/*` backend contracts and endpoints as Vue |
| AC-4.2 | Clean build & tests | Fresh `react-starter-kit` project | Running `npm run build` and `php scribe test` | Both pass with zero errors across `main`, `teams`, `workos`, `workos-teams` |
