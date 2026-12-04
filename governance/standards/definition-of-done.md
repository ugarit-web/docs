# Ugarit Web Ecosystem — Definition of Done (Strict)

> **Inherits From:** [`../../../../docs/standards/definition-of-done.md`](../../../../docs/standards/definition-of-done.md)

Every `ugarit-web` story or release is **DONE** only when:

1. **Zero Legacy Artifacts:** No `app/` directory, no `DTOs/` or `Services/` folders inside `artifacts/`, no `laravel/*` or `illuminate/*` dependencies.
2. **Database & Seeding Integrity:** `php scribe migrate:fresh --seed --force` succeeds end-to-end with exit code 0.
3. **Test & Static Analysis Gates:** `php ./vendor/bin/pest`, `ugarit/pint --test`, and `ugaritstan` pass with zero errors.
4. **Asset Build Clean:** `npm install` and `npm run build` succeed cleanly (zero 404s, zero `[PLUGIN_TIMINGS]` warnings).
5. **Starter Kit Branch Parity:** Any change to a starter kit is synchronized across `main`, `teams`, `workos`, `workos-teams` (and `components` for Livewire).
6. **Live Lab Sync:** UI and architectural changes are reflected in `j:\ugarit\ugarit-web\lab\`.
7. **Approved Release:** Explicit Vision Leader approval obtained before committing, tagging (`v[MAJOR].[MINOR].[PATCH]`), pushing to `ugarit-web`, syncing Packagist, and running `composer clear-cache`.
