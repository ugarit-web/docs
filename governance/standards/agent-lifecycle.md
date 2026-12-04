# Ugarit Web Ecosystem — AI Agent Operating Lifecycle

> **Inherits From:** [`../../../../docs/standards/agent-lifecycle.md`](../../../../docs/standards/agent-lifecycle.md)  
> **Enforced By:** `j:\ugarit\ugarit-web\.governance\agent-contract.json` (`strictMode: true`)

---

## 1. Web-Specific Agent Guardrails

1. **Read Sector Governance First:** Before editing any `ugarit-web` repository, review `02-spec.md`, `03-domain.md`, `04-architecture.md`, and `adr/`.
2. **Scribe-First:** Run `php scribe list make` and use official `scribe` generators before manually creating artifact files.
3. **Never Reintroduce Monolithic Folders:** Agents MUST NEVER recreate `app/`, root `database/` (after `US-001`), or legacy `DTOs/` / `Services/` folders.
4. **Never Inject AI Tooling into `ugarit-web`:** Never add `ugarit/boost`, `AGENTS.md`, `CLAUDE.md`, or `.mcp.json` into `installer` or `ugarit/ugarit`.
5. **Verify Before Reporting:** Run `php scribe migrate:fresh --seed --force` and `php ./vendor/bin/pest` before reporting any task complete.
