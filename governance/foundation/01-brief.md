# Ugarit Web Ecosystem — Sector Brief & Release Roadmap

> **Inherits From:** Sovereign Root Vision ([`../../docs/foundation/01-brief.md`](../../docs/foundation/01-brief.md))  
> **Sector Organization:** `ugarit-web` (GitHub) / `ugarit/*` & `ugarit-artifacts/*` (Packagist)  
> **Governance Profile:** `strict` (`fail_on_warning: true`)  
> **Vision Leader:** Muath R Abu Ouda (`@muathrabuouda`)

---

## 1. Sector Mandate

**`ugarit-web`** delivers the independent PHP/Web engineering stack of the Ugarit Ecosystem:
- **Core Runtime Engine:** `ugarit/framework` (`Heritage\*` namespace) and `scribe` CLI.
- **Application Skeleton:** `ugarit/ugarit` — pure ADA layout (`apps/` + `artifacts/`, zero `app/`, zero root `database/`).
- **Installer CLI:** `ugarit/installer` (`ugarit new`) — lean, fast, zero AI/Boost coupling.
- **Modular Domain Artifacts:** Standalone Backend packages (`ugarit-artifacts/*`) strictly decoupled from Frontend UI layers.
- **Composable Starter Kits:** `vue-starter-kit`, `react-starter-kit`, `svelte-starter-kit`, `livewire-starter-kit` assembled from official artifact repositories.

## 2. Four-Phase Strategic Release Roadmap

| Phase | Milestone | Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Base Web Skeleton (No Starter Kit) | `ugarit/ugarit` (`apps/web` + ADA artifacts + zero root `database/` + pure Arabic welcome UI + zero emojis) | In Progress (`US-001`) |
| **Phase 2** | Independent Artifacts (Backend ≠ Frontend) | Standalone `ugarit-artifacts/{i18n, l10n, geography, users, cache, queues}` packages on GitHub & Packagist | Planned (`US-002`) |
| **Phase 3** | Vue Starter Kit (Composable Assembly) | `ugarit-web/vue-starter-kit` assembling backend artifacts + Vue frontend layers + `apps/{web, panel, auth}` across `main`, `teams`, `workos`, `workos-teams` | Planned (`US-003`) |
| **Phase 4** | React Starter Kit (& Svelte/Livewire) | `ugarit-web/react-starter-kit` reusing identical backend artifacts with React UI layer | Planned (`US-004`) |
