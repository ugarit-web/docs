# ADR-0004: Backend/Frontend Decoupling & Composable Starter Kits

- **Status:** Accepted
- **Date:** 2026-12-03
- **Author:** Muath R Abu Ouda (`@muathrabuouda`)
- **Scope:** `ugarit-web`

## Context

Copying full artifact code into `vue-starter-kit`, `react-starter-kit`, `svelte-starter-kit`, and `livewire-starter-kit` creates maintenance drift and prevents independent versioning of backend domains.

## Decision

1. Release each domain artifact as an independent Backend-only Composer package (`ugarit-artifacts/*`) with zero frontend framework coupling.
2. Release frontend UI layers separately per stack (Vue, React, etc.).
3. Build `vue-starter-kit`, `react-starter-kit`, and subsequent starter kits as **Composable Assemblies** pulling official backend artifact packages + stack-specific frontend layers.

## Consequences

- Bug fixes or improvements in any backend artifact propagate cleanly via Composer to all starter kits.
- Adding a new frontend stack requires zero duplication of backend domain logic.
