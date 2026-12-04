# ADR-0001: Artifact-Driven Architecture (`apps/` vs `artifacts/`)

- **Status:** Accepted
- **Date:** 2026-12-03
- **Author:** Muath R Abu Ouda (`@muathrabuouda`)
- **Scope:** `ugarit-web`

## Context

Traditional monolithic `app/` directories mix presentation controllers, domain models, business workflows, and infrastructure providers into one flat namespace, making modular extraction and multi-surface apps difficult.

## Decision

Eliminate the monolithic `app/` folder completely across all `ugarit-web` skeletons and starter kits:
- **`apps/`** houses delivery surfaces (`apps/web`, `apps/panel`, `apps/auth`) under `Apps\*`.
- **`artifacts/`** houses isolated, self-contained domain modules under `Ugarit\Artifacts\*` using `Capabilities`, `Features` (`$this->flow`), `Parcels`, `Repositories`, `Policies`, `Rules`, and `Outcomes` (no legacy `DTOs/` or `Services/`).

## Consequences

- Every domain is modular, testable, and extractable into an independent Composer package.
- Delivery surfaces can be added or swapped (Blade, Vue, React) without touching domain business logic.
