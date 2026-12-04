# Ugarit Web Ecosystem — Engineering Lessons Learned

| Date | Incident / Finding | Root Cause | Permanent Guardrail |
| :--- | :--- | :--- | :--- |
| 2026-11-26 | `composer.lock` mismatch warning on `ugarit new` | Skeleton committed `composer.lock` | Untrack `composer.lock` in skeletons and add to `.gitignore` |
| 2026-11-26 | `Language::translations(): Relation` fatal error | `Translatable` trait narrowed return type to `HasMany` | Widen `translations()` and `localizedTranslations()` return type to `Relation` |
| 2026-11-26 | `npm E404` on `ugarit-vite-plugin` | Package not published to npmjs.org | Reference `github:ugarit-web/vite-plugin#v1.00.01` until official npm publish |
| 2026-12-01 | `composer dump-autoload` took >120s on `J:` drive | Windows Defender scanning 10,048 PHP files during `--optimize` | Clear `bootstrap/cache/*.php` and use non-optimized dump during local dev iterations |
| 2026-12-02 | `ugarit new` hung during `boost:install` | AI scaffolding coupled inside web installer | Decouple all AI/Boost tooling out of `ugarit-web/installer` into external `ugarit-ai` |
| 2026-12-03 | Welcome page displayed stale `v1.01.00` / `v1.00.00` | Hardcoded Blade badge + outdated `Application::VERSION` | Keep `Application::VERSION` synced on releases and read `Composer\InstalledVersions` dynamically |
