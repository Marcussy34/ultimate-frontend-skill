# Component Libraries & Registries

Verified against live docs 2026-08-28. Registries churn — if a command fails, re-check that library's docs with firecrawl before improvising. shadcn CLI: `shadcn@4.x`.

Contents: [Base: shadcn/ui](#base-shadcnui) · [Accent registries](#accent-registries-install-into-the-shadcn-base) · [Dashboards & data viz](#dashboards--data-viz) · [Tooling](#tooling) · [Alternative base systems](#alternative-base-systems-do-not-mix-with-shadcn) · [Not registries](#not-registries)

## Base: shadcn/ui

Always the base system (user rule). Docs: ui.shadcn.com

```bash
npx shadcn@latest init                 # new or existing project
npx shadcn@latest add button card      # official components
```

**Third-party registries** are configured as namespaces in `components.json`, then installed like official components:

```jsonc
// components.json
{ "registries": { "@kokonutui": "https://kokonutui.com/r/{name}.json" } }
```

```bash
npx shadcn@latest add @kokonutui/particle-button   # namespaced install
npx shadcn@latest add "https://magicui.design/r/globe"  # direct-URL install also works
npx shadcn@latest search <query>       # search configured registries
```

Registry items declare their own npm dependencies — the CLI installs them automatically. Namespace docs: ui.shadcn.com/docs/registry/namespace

## Accent registries (install into the shadcn base)

| Library | Best at | Install (verified) |
|---|---|---|
| **Magic UI** (magicui.design) | Marquees, bento grids, globes, animated text, hero effects — the landing-page workhorse | Same process as shadcn; direct URL form: `npx shadcn@latest add "https://magicui.design/r/<name>"` (registry serves shadcn schema). Pro tier = paid blocks/templates |
| **Aceternity UI** (ui.aceternity.com) | Award-bait: spotlights, 3D cards, hero parallax, moving borders, lamp effects | `npx shadcn@latest add [component-or-url]` per component page |
| **Kokonut UI** (kokonutui.com) | Polished cards, buttons, inputs, AI-chat components (~100, Tailwind v4) | Namespace `@kokonutui` (config above), then `npx shadcn@latest add @kokonutui/particle-button` |
| **Animate UI** (animate-ui.com) | Animated primitives, components, and icons as a distribution (Vercel OSS) | `npx shadcn@latest init` then `npx shadcn@latest add @animate-ui/primitives-texts-sliding-number` (browse docs for names) |
| **React Bits** (reactbits.dev) | Physics/canvas-feel interactive pieces: Aurora, particles, text effects. Vite/Next/Astro/Remix | `npx shadcn@latest add @react-bits/Aurora-TS-TW` (variants: `-TS-TW` = TypeScript+Tailwind; jsrepo alternative offered) |
| **21st.dev** | Marketplace aggregating many shadcn-style registries — search when the above lack a component | Per-component install command shown on each listing page |

Re-theme every accent to project tokens after install — a pasted component keeping its demo palette is slop.

## Dashboards & data viz

| Library | Best at | Install (verified) |
|---|---|---|
| **Tremor** (tremor.so) | Charts, KPI cards, dashboard blocks | Both models offered: copy-paste components and npm package; blocks at blocks.tremor.so |
| **Bklit UI** (bklit.com) | Design-engineered data-viz components (Vercel OSS; used by Motion, Prisma) | shadcn trusted registry, namespace `@bklit` — prereq `npx shadcn@latest init`, config per bklit.com/docs/installation |

Pair with the `dataviz` skill for chart design rules.

## Tooling

- **tweakcn** (tweakcn.com) — open-source visual theme editor for shadcn/ui (endorsed by shadcn). Build the palette at tweakcn.com/editor/theme, export CSS variables into the project. Use after `brand-design` decides direction.

## Alternative base systems (do NOT mix with shadcn)

Reach for these only when a project explicitly standardizes on them:

- **HeroUI** (heroui.com) — full React design system, `npm install @heroui/react` (v3). Own theming/runtime.
- **DaisyUI** (daisyui.com) — Tailwind plugin, class-based components: `npm i -D daisyui@latest`, then in CSS: `@import "tailwindcss"; @plugin "daisyui";` (v5). Framework-agnostic.
- **Origin UI** — pivoted: now a Base UI-based library at coss.com/ui ("particles", 508 components). No longer shadcn-compatible copy-paste — treat as its own system.

## Not registries

- **Aura** (aura.build) — AI landing-page generator (paid product) with a community gallery. Use for inspiration or scaffolds, not component installs.
