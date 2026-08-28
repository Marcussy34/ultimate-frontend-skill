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
| **Magic UI** (magicui.design) | Marquees, bento grids, globes, animated text, hero effects — the landing-page workhorse | `npx shadcn@latest add @magicui/marquee`; direct URL form `npx shadcn@latest add "https://magicui.design/r/<name>"` also works (registry serves shadcn schema). Pro tier = paid blocks/templates |
| **Aceternity UI** (ui.aceternity.com) | Award-bait: spotlights, 3D cards, hero parallax, moving borders, lamp effects | Namespaced, shown per component page: `npx shadcn@latest add @aceternity/infinite-moving-cards` |
| **Kokonut UI** (kokonutui.com) | Polished cards, buttons, inputs, AI-chat components (~100, Tailwind v4) | Namespace `@kokonutui` (config above), then `npx shadcn@latest add @kokonutui/particle-button` |
| **Animate UI** (animate-ui.com) | Animated primitives, components, and icons as a distribution (Vercel OSS) | `npx shadcn@latest init` then `npx shadcn@latest add @animate-ui/primitives-texts-sliding-number` (browse docs for names) |
| **React Bits** (reactbits.dev) | Physics/canvas-feel interactive pieces: Aurora, particles, text effects. Vite/Next/Astro/Remix | `npx shadcn@latest add @react-bits/Aurora-TS-TW` (variants: `-TS-TW` = TypeScript+Tailwind; jsrepo alternative offered) |
| **21st.dev** | Marketplace aggregating many shadcn-style registries — search when the above lack a component | URL form per listing: `npx shadcn@latest add "https://21st.dev/r/<author>/<component>"`. Quality varies by author — review before re-theming |

Re-theme every accent to project tokens after install — a pasted component keeping its demo palette is slop.

## Dashboards & data viz

| Library | Best at | Install (verified) |
|---|---|---|
| **Tremor** (tremor.so, Vercel-owned) | Charts, KPI cards, dashboard blocks | Copy-paste ("Tremor Raw", React 18.2+, Tailwind v4) is the current model — the `@tremor/react` npm package is legacy; don't start new work on it. Blocks at blocks.tremor.so |
| **Bklit UI** (bklit.com) | Design-engineered data-viz components (Vercel OSS; used by Motion, Prisma) | shadcn trusted registry, namespace `@bklit` — prereq `npx shadcn@latest init`, config per bklit.com/docs/installation |

Pair with the `dataviz` skill for chart design rules.

## Tooling

- **tweakcn** (tweakcn.com) — open-source visual theme editor for shadcn/ui (endorsed by shadcn). Build the palette at tweakcn.com/editor/theme, then apply via `npx shadcn@latest add https://tweakcn.com/r/themes/<theme-id>` or copy the CSS variables. Use after `brand-design` decides direction.

## Alternative base systems (do NOT mix with shadcn)

Reach for these only when a project explicitly standardizes on them:

- **HeroUI** (heroui.com, ex-NextUI) — full React design system on React Aria. v3 (Tailwind v4 + React 19 native): `npm i @heroui/styles @heroui/react`. Legacy v2 lives at v2.heroui.com. Own theming/runtime.
- **DaisyUI** (daisyui.com) — Tailwind plugin, class-based components: `npm i -D daisyui@latest`, then in CSS: `@import "tailwindcss"; @plugin "daisyui";` (v5). Framework-agnostic, zero JS (no ARIA behavior — you wire interactivity).
- **coss ui** (formerly Origin UI; coss.com/ui) — 500+ "particles" built on Base UI, not Radix. Installs through the shadcn CLI with its own style: `npx shadcn@latest init @coss/style`, then `npx shadcn@latest add @coss/ui` or per-component `@coss/button`. Its primitive and style layer differ from stock shadcn — adopt as the project's base deliberately, never sprinkled into a Radix/shadcn project.

## Not registries

- **Aura** (aura.build) — AI landing-page generator (paid product) with a community gallery. Use for inspiration or scaffolds, not component installs.
