# Ugarit Web Ecosystem — Approved Dependencies Policy

> **Constitutional Prohibition:** `laravel/*` and `illuminate/*` packages are **strictly forbidden** in every `ugarit-web` repository. Any third-party library depending on them must be forked, totally rebranded under `Heritage\*` / `Ugarit\*`, MIT-licensed, and tagged from `v1.00.00`.

## Approved First-Party & Core Packages

| Package | Vendor | Purpose |
| :--- | :--- | :--- |
| `ugarit/framework` | `ugarit-web` | Core runtime framework (`Heritage\*`) |
| `ugarit/ugarit` | `ugarit-web` | Base ADA application skeleton |
| `ugarit/installer` | `ugarit-web` | Global `ugarit new` CLI installer |
| `ugarit/tinker` | `ugarit-web` | Interactive REPL |
| `ugarit/pint` | `ugarit-web` | Code formatter |
| `ugarit/pail`, `ugarit/pao` | `ugarit-web` | Log tailing & process runner |
| `ugaritco/pest-plugin-ugarit` | `ugarit-web` | Pest testing plugin (`php scribe test`) |
| `ugaritco/ugaritstan` | `ugarit-web` | Static analysis |
| `ugarit-artifacts/*` | `ugarit-artifacts` | Modular backend domain artifacts (`i18n`, `l10n`, `geography`, `users`, `cache`, `queues`) |
| `ugarit-vite-plugin` | `github:ugarit-web/vite-plugin` | Vite asset & Blade HMR plugin |
