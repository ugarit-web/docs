# Ugarit Web Sector — Architectural Blueprint (ADA)

> **Inherits From:** Sovereign Root Architecture ([`../../../../docs/foundation/04-architecture.md`](../../../../docs/foundation/04-architecture.md))  
> **Universal ADRs Applied:** `ADR-0004` (ADA), `ADR-0005` (Engine vs. Artifact Ownership), `ADR-0006` (`i18n`/`l10n` Separation), `ADR-0007` (Headless Domain / Presentation Decoupling)  
> **Technical Specification Appendices:** [`./specs/`](./specs/)

---

## 1. Architectural Overview & System Topology

The Ugarit Web Sector implements the universal **Artifact-Driven Architecture (ADA)** in PHP (`ugarit/framework` under `Heritage\*`), TypeScript, Blade, Inertia, Vue, React, Svelte, and Livewire. It eliminates the monolithic `app/` and root `database/` directories in favor of two strictly separated layers:

- **`apps/` (Delivery Surfaces):** Thin HTTP, routing, Inertia/Blade, and UI presentation shells (`apps/web`, `apps/panel`, `apps/auth`).
- **`artifacts/` (Bounded Domain Modules):** Completely self-contained, headless vertical slices (`i18n`, `l10n`, `geography`, `users`, `cache`, `queues`, etc.) that own their schemas, models, repositories, parcels, capabilities, features, policies, events, translations, and tests.

```mermaid
flowchart LR
    Client["Browser / API Client"] --> Surface["apps/{web, panel, auth}<br/>Thin Controllers & FormRequests"]
    Surface -->|"Parcel (Immutable DTO)"| Feature["artifacts/{slug}/Features<br/>Workflow Orchestration ($this->flow)"]
    Feature -->|"Atomic Steps"| Cap["artifacts/{slug}/Capabilities<br/>Single-Responsibility + #[Authorize]"]
    Cap -->|"RepositoryInterface"| Repo["Eloquent Repository<br/>Strict Persistence Boundary"]
    Repo --> DB[("Database / Redis / Queues")]
    Feature -->|"Outcome + Result Enum"| Surface
```

---

## 2. Top-Level Application Anatomy

```text
project-root/
├── apps/                       # Delivery Surfaces (HTTP/UI Presentation)
│   ├── web/                    # Public Web Surface (Blade / Inertia)
│   │   ├── routes/web.php
│   │   └── src/{Http, Providers}
│   ├── panel/                  # Admin / Dashboard Surface (Starter Kits)
│   └── auth/                   # Authentication & Security Surface (Starter Kits)
├── artifacts/                  # Self-Contained Domain Modules (ADA)
│   ├── i18n/                   # Languages, Script Direction, & Translations
│   ├── l10n/                   # Locales & DatabaseLocaleResolver
│   ├── geography/              # Countries -> Administrative Locations
│   ├── users/                  # Users, Sessions, Password Reset Tokens
│   ├── cache/                  # Cache Store & Distributed Atomic Locks
│   └── queues/                 # Jobs, Job Batches, & Failed Jobs
├── bootstrap/                  # Kernel & Provider Registration
├── config/                     # Application Configuration Bridges
├── public/                     # Web Entrypoint & Built Assets
├── resources/                  # Views, CSS Tokens, & Frontend Assets
├── routes/                     # Central Multi-Surface Dispatcher
├── storage/                    # Runtime Files (logs, cache, database/database.sqlite)
└── tests/                      # Pest Test Suites & Arch Tests
```

### Artifact Internal Anatomy (`artifacts/<slug>/`)
Every artifact is governed by its `art.php` manifest (declaring `slug`, `version`, `providers`, `$requires` topological dependencies, and `seeders`) and contains:
- `src/Contracts/Repositories/` — Persistence interfaces (`*RepositoryInterface`).
- `src/Repositories/` — Eloquent implementations bound via the artifact's `ServiceProvider`.
- `src/Models/` — Eloquent models (with `Translatable` concern where multilingual).
- `src/Parcels/` — Immutable `readonly` DTOs (`Parcels In`).
- `src/Capabilities/` — Atomic single-responsibility operations guarded by `#[Authorize]`.
- `src/Features/` — Multi-step workflows orchestrated via `$this->flow` and `FlowState`.
- `src/Enums/` — Domain status and `Result` enums.
- `src/Http/{Controllers, Requests, Resources}/` — Thin endpoints, `FormRequest` (`#[ForAction]`), and API resources.
- `src/Policies/` — Fine-grained RBAC authorization policies.
- `database/{migrations, factories, seeders}/` — Artifact-owned schema and seeders (never in root `database/`).
- `lang/` — Artifact-namespaced localization dictionaries synchronized via `php scribe lang:sync`.
- `DOMAIN.md`, `ARCHITECTURE.md`, `SCHEMA.md` — Mandatory local artifact specifications.

---

## 3. Mandatory Execution Flow Chain & Invariants

```text
FormRequest (#[ForAction]) -> Parcel -> Feature ($this->flow) / Capability (#[Authorize]) -> RepositoryInterface -> Eloquent -> Outcome -> Responder
```

1. **Zero Direct DB/Eloquent in Business Logic:** Features and Capabilities MUST NEVER call `DB::table(...)`, `Model::create(...)`, `Model::update(...)`, or `Model::where(...)`. Every query and mutation flows through a bound `*RepositoryInterface`.
2. **Parcels In, Models/Outcomes Out:** Domain boundaries accept immutable `Parcel` objects and return Models, Collections, or typed `Outcome` envelopes (`Result` enum + payload + responder helpers `page()`, `back()`, `redirectRoute()`).
3. **Dual Execution Model (`Capabilities` vs. `Features`):**
   - **Capabilities** are atomic, single-responsibility domain actions (e.g., `SaveLanguageCapability`, `SaveLanguageTranslationCapability`) protected by `#[Authorize]`.
   - **Features** compose multiple Capabilities inside atomic database transactions using the Flow Engine (`$this->flow`) and `FlowState` context passing.
4. **Decoupled Multilingual Persistence:** Translatable models NEVER call `$model->setTranslation(...)` or `saveWithTranslations(...)` inside repositories. A Feature orchestrates the base model Capability followed by the dedicated Translation Capability inside one `$this->flow` transaction.
5. **No Manual `Validator::make`:** All HTTP validation is declared in `Heritage\Foundation\Http\FormRequest` subclasses with `#[ForAction]` attributes.
6. **Scribe-First Scaffolding:** All structural artifacts, models, capabilities, features, parcels, outcomes, enums, and panels are scaffolded via `php scribe make:*`.

---

## 4. Multi-Surface Delivery Architecture (`apps/`)

Applications scale cleanly across independent delivery surfaces without duplicating business logic:
- **`apps/web`:** Public-facing web experience (SEO, SSR/Blade or Inertia).
- **`apps/panel`:** Administrative back-office and tenant dashboards.
- **`apps/auth`:** Centralized authentication, 2FA, session management, and password recovery.
- **Routing & Domains:** A central `routes/` dispatcher maps each surface by subdomain or path prefix driven by environment configuration, with full **Wayfinder** typed route/form generation for TypeScript frontends.
- **Headless Backend Artifacts:** Core artifacts (`ugarit-artifacts/*`) are published as backend-only Composer packages with zero Inertia/Vue/React hard coupling (e.g., optional Inertia middleware guarded with `class_exists(\Inertia\Inertia::class)`).

---

## 5. Identity, Authentication, & RBAC Architecture

- **Actor & User Separation:** `artifacts/users` owns core identity, sessions, and password reset tokens, designed to scale into full actor/tenant/RBAC architectures without schema collisions.
- **Fine-Grained Authorization:** Policies are enforced declaratively on Capabilities via `#[Authorize]` rather than scattered `if` checks inside controllers.
- **Security Invariants:** Session hardening, CSRF protection, rate limiting (`throttle`), 2FA, and zero hardcoded secrets are enforced by `ugarit-web/.governance/policy.json`.

---

## 6. Internationalization (`i18n`) & Localization (`l10n`) Separation

- **`artifacts/i18n` (Internationalization):** Owns languages, ISO codes, script direction (`rtl`/`ltr`), and Eloquent translation storage (`Schema::createTranslatable`, `Schema::tableTranslatable`, `withTranslations()`).
- **`artifacts/l10n` (Localization):** Owns regional locales, formatting rules, URL locale prefixing, and `DatabaseLocaleResolver`.
- **Bidirectional Layout Synchronization:** HTML `dir` (`rtl`/`ltr`) and `lang` attributes stay synchronized with the active locale, and CSS uses logical properties exclusively (`ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`).

---

## 7. Frontend Atomic Composition & Design System

- **Location IS Scope:** UI elements follow strict Atomic Design hierarchy (`Component` vs. `Partial` vs. `Section`) across System (`resources/js/components/ui/`), Application (`apps/<surface>/`), and Artifact (`artifacts/<slug>/resources/`) boundaries.
- **Ugarit Design System:** Enforces the 70-20-10 color distribution (`Mist #F5F5F5`, `White #FFFFFF`, `Ink #16211C`, `Graphite #333333`, `Green #14A800` as accent-only, `Green Wash #EAF6E8`), self-hosted `IBM Plex Sans Arabic` / `IBM Plex Sans` / `IBM Plex Mono`, and Reka UI / shadcn-vue / Radix primitives.

---

## 8. Deep Technical Specification Appendices

Detailed engineering specifications, full code contracts, and migration blueprints live inside the Foundation pillar at [`./specs/`](./specs/):

| Appendix | Path | Scope |
| :--- | :--- | :--- |
| **ADA Complete Specification** | [`./specs/ada-specification.md`](./specs/ada-specification.md) | Exhaustive Artifact-Driven Architecture reference, `art.php` manifest schema, Flow Engine, and Scribe generators. |
| **Multi-App Surface Architecture** | [`./specs/multi-app-surface.md`](./specs/multi-app-surface.md) | `apps/{web,panel,auth}` surface isolation, domain/path routing, and Wayfinder integration. |
| **Identity, Auth, & RBAC** | [`./specs/identity-auth-rbac.md`](./specs/identity-auth-rbac.md) | Authentication guards, actor models, policies, `#[Authorize]`, and RBAC matrices. |
| **`i18n` / `l10n` Separation** | [`./specs/i18n-l10n-separation.md`](./specs/i18n-l10n-separation.md) | Decoupling `artifacts/i18n` from `artifacts/l10n`, `DatabaseLocaleResolver`, and multilingual Eloquent architecture. |
