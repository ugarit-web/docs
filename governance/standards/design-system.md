# Ugarit Web Ecosystem — Design System Standard

> **Inherits From:** Sovereign Design System ([`../../../../docs/standards/design-system.md`](../../../../docs/standards/design-system.md))

---

## 1. Non-Negotiable UI Rules for `ugarit-web`

- **Green Is an Accent, Never a Background:** `#14A800` is reserved for primary actions, active states, keywords, and numeric highlights. Page canvas is Mist (`#F5F5F5`), cards/containers are White (`#FFFFFF`), tags/badges/icon tiles are Green Wash (`#EAF6E8`).
- **70-20-10 / 70-25-5 Distribution:** 70% Mist & White, 25% Ink (`#16211C`) & Graphite (`#333333`), 5% Green (`#14A800`).
- **Bidirectional RTL/LTR Support:** Use logical CSS properties (`margin-inline-start`, `padding-inline-end`, `text-start`) across Blade, Vue, and React surfaces.
- **Typography:** `IBM Plex Sans Arabic`, `IBM Plex Sans`, and `IBM Plex Mono`.
- **Zero Emojis:** All UI icons MUST be crisp inline SVGs or Lucide vector icons. Never embed Unicode emojis in views or components.
- **Pure Arabic Copy:** Arabic surfaces (`welcome.blade.php`, Arabic locales) use pure, professional Arabic without mixed English labels (except CLI commands and handles such as `@muathrabuouda`).
