# Ugarit Web Ecosystem — Coding Standards (ADA & PHP 8.3+)

> **Inherits From:** [`../../../../docs/standards/coding-standards.md`](../../../../docs/standards/coding-standards.md)

---

## 1. Mandatory ADA Architectural Laws

- **Scribe-First Scaffolding:** Always use `php scribe make:artifact`, `make:model`, `make:capability`, `make:feature`, `make:parcel`, `make:outcome`, `make:enum` before authoring structural files.
- **Strict Repository Boundary:** Features and Capabilities MUST NEVER call `DB::table(...)` or direct Eloquent persistence (`Model::create()`, `Model::update()`, `Model::where()`). All persistence passes through `RepositoryInterface` (`Parcels In -> Models/Outcomes Out`).
- **Flow Engine in Features:** Features orchestrate multi-step workflows exclusively via `$this->flow(...)` and `->each(...)` for translations — zero manual `DB::transaction`, `try/catch`, or procedural `setTranslation(...)`.
- **FormRequest Validation Only:** Use `Heritage\Foundation\Http\FormRequest` annotated with `#[ForAction(ActionClass::class)]`. `Validator::make` is strictly forbidden.
- **Authorization Attributes:** Protect Capabilities with `#[Authorize('ability', Model::class)]` backed by domain `Policy` classes.

## 2. English-Only Code Documentation

- All PHP, TypeScript, Vue, React, and Blade code comments and DocBlocks MUST be written strictly in English (`@param`, `@return`, `@throws` + step-by-step inline comments).

## 3. Quality Tooling

- Formatting: `ugarit/pint`
- Static Analysis: `ugaritco/ugaritstan`
- Testing: Pest via `ugaritco/pest-plugin-ugarit` (`php scribe test` / `php ./vendor/bin/pest`)
- Vite Build: Set `rolldownOptions.checks.pluginTimings = false` in `vite.config.ts`.
