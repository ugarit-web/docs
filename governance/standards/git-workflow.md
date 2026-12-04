# Ugarit Web Ecosystem — Git Workflow & Branching Standard

> **Inherits From:** [`../../../../docs/standards/git-workflow.md`](../../../../docs/standards/git-workflow.md)

---

## 1. Organization & Remotes

- GitHub Organization: `https://github.com/ugarit-web/<repo>.git`
- Artifact Packages Organization: `https://github.com/ugarit-artifacts/<artifact>.git`
- Primary Branch: `main`

## 2. Starter Kit Multi-Branch Law

Every update to `vue-starter-kit`, `react-starter-kit`, `svelte-starter-kit`, or `livewire-starter-kit` MUST be synchronized across:
- `main`
- `teams`
- `workos`
- `workos-teams`
- `components` (Livewire only)

## 3. Skeleton Lockfile Law

Application skeletons (`ugarit/ugarit`, starter kits) MUST NOT track `composer.lock` or `package-lock.json` in Git; both belong in `.gitignore` so `ugarit new` resolves clean, up-to-date dependencies dynamically.

## 4. Commit & Release Authorization

No automated commits, tags, pushes, or Packagist syncs without explicit Vision Leader approval. Always run `composer clear-cache` after publishing tags.
