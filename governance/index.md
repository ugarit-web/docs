# Ugarit Web Sector — Documentation & Governance Index

> **Inherits From:** Sovereign Root Governance ([`../../../docs/index.md`](../../../docs/index.md))  
> **Unified Documentation Root:** `j:\ugarit\ugarit-web\docs\` (`https://github.com/ugarit-web/docs.git`)  
> **Governance Root (`docs_dir`):** `docs/governance/`  
> **Governance Profile:** `strict` (`fail_on_warning: true`)

---

## 1. Web Sector Governance (`docs/governance/`)

| Pillar | Key Documents |
| :--- | :--- |
| **Foundation** | [`foundation/01-brief.md`](foundation/01-brief.md), [`foundation/02-spec.md`](foundation/02-spec.md), [`foundation/03-domain.md`](foundation/03-domain.md), [`foundation/04-architecture.md`](foundation/04-architecture.md), [`foundation/adr/`](foundation/adr/), [`foundation/specs/`](foundation/specs/) |
| **Standards** | [`standards/coding-standards.md`](standards/coding-standards.md), [`standards/design-system.md`](standards/design-system.md), [`standards/dependencies.md`](standards/dependencies.md), [`standards/git-workflow.md`](standards/git-workflow.md), [`standards/definition-of-done.md`](standards/definition-of-done.md), [`standards/agent-lifecycle.md`](standards/agent-lifecycle.md), [`standards/runbook.md`](standards/runbook.md) |
| **Lifecycle** | [`lifecycle/progress.md`](lifecycle/progress.md), [`lifecycle/lessons.md`](lifecycle/lessons.md), [`lifecycle/context-order.md`](lifecycle/context-order.md), [`lifecycle/threat-model/`](lifecycle/threat-model/) |

---

## 2. Deep Web Architectural Appendices (`foundation/specs/`)

| Document | Scope |
| :--- | :--- |
| [`foundation/specs/ada-specification.md`](foundation/specs/ada-specification.md) | Complete Artifact-Driven Architecture (ADA) & `scribe` generation manual |
| [`foundation/specs/multi-app-surface.md`](foundation/specs/multi-app-surface.md) | Multi-surface delivery architecture (`apps/web`, `apps/panel`, `apps/auth`) |
| [`foundation/specs/identity-auth-rbac.md`](foundation/specs/identity-auth-rbac.md) | Unified Identity, Authentication, Credentials, Passkeys & RBAC specification |
| [`foundation/specs/i18n-l10n-separation.md`](foundation/specs/i18n-l10n-separation.md) | Architectural separation of `i18n` (languages/translations) and `l10n` (locales/resolver) |

---

## 3. Ugarit Web Framework Developer Documentation (`../`)

All public developer documentation lives inside `j:\ugarit\ugarit-web\docs\` organized into 11 thematic directories (indexed in [`../documentation.md`](../documentation.md)):

| Folder | Contents |
| :--- | :--- |
| [`../prologue/`](../prologue/) | Release notes, upgrade guide, contribution guide |
| [`../getting-started/`](../getting-started/) | Installation, configuration, directory structure, design system, frontend, starter kits, deployment |
| [`../architecture-concepts/`](../architecture-concepts/) | Artifacts (ADA), capabilities, features, request lifecycle, container, providers, facades |
| [`../basics/`](../basics/) | Routing, middleware, CSRF, controllers, requests, responses, views, Blade, Vite, URLs, session, validation, errors, logging |
| [`../digging-deeper/`](../digging-deeper/) | Scribe console, broadcasting, cache, collections, concurrency, context, contracts, events, storage, helpers, HTTP client, images, localization, mail, notifications, packages, processes, queues, rate limiting, search, strings, scheduling |
| [`../security/`](../security/) | Authentication, authorization, email verification, encryption, hashing, password reset |
| [`../database/`](../database/) | Database getting started, query builder, pagination, migrations, seeding, Redis, MongoDB |
| [`../eloquent/`](../eloquent/) | Eloquent ORM, relationships, collections, mutators, resources, serialization, factories, translations |
| [`../ai/`](../ai/) | Agentic development, AI SDK, MCP, Boost |
| [`../testing/`](../testing/) | Testing getting started, HTTP tests, console tests, database testing, mocking |
| [`../packages/`](../packages/) | First-party Ugarit packages (Cashier, Dusk, Envoy, Fortify, Folio, Horizon, Octane, Passport, Pennant, Pint, Precognition, Prompts, Pulse, Reverb, Sail, Sanctum, Scout, Socialite, Telescope, Valet, etc.) |

---

## 4. Per-Artifact Local Documentation Standard

Every modular artifact inside `artifacts/<slug>/` maintains its own self-contained 3-file technical documentation:
- `DOMAIN.md` — Bounded context & ubiquitous language
- `ARCHITECTURE.md` — Capabilities matrix & Mermaid flows
- `SCHEMA.md` — Database schema & Entity-Relationship Diagram (ERD)
