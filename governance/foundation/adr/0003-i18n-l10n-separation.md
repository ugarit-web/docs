# ADR-0003: Separation of Internationalization (`i18n`) and Localization (`l10n`)

- **Status:** Accepted
- **Date:** 2026-12-03
- **Author:** Muath R Abu Ouda (`@muathrabuouda`)
- **Scope:** `ugarit-web`

## Context

Bundling language catalogs and dynamic entity translations together with regional locales, database locale resolution, and language-file overrides created unnecessary coupling inside a single `i18n` module.

## Decision

Separate into two distinct artifacts:
- **`artifacts/i18n`**: ISO-639 language catalog and dynamic translatable entity contracts.
- **`artifacts/l10n`**: Regional locales (`locales`), `DatabaseLocaleResolver`, `LocaleHelper`, and language-file override management (declaring `$requires = ['i18n.languages']`).

## Consequences

- Clear single responsibility between linguistic catalogs (`i18n`) and regional runtime resolution (`l10n`).
- `config/locale.php` acts as a clean bridge delegating to artifact configurations.
