---
name: ultimate-frontend
description: Resource and routing layer for building award-level frontends — which UI library, component registry, animation stack, icon set, or inspiration source to use, and the exact verified install command for each. Use when building or styling any website, landing page, portfolio, dashboard, hero/bento/marquee section, or web app UI; when choosing between component libraries; when installing shadcn registry components; when adding page-load, scroll, entrance, stagger, or micro animations (or fixing janky ones); when picking icons; or when mining design inspiration into a design brief. Triggers include "landing page", "website", "make it award-winning", "beautiful UI", "which UI library", "add a component from", "hero section", "bento grid", "smooth scroll", "stagger animation", "page feels janky", "find design inspiration". Composes with frontend-design-guidelines (craft rules) and design-taste (direction) — this skill supplies WHAT to use and HOW to get it.
---

# Ultimate Frontend

Routing layer for frontend resources. Supply the right library, registry command, animation tool, icon set, or inspiration workflow — then hand craft and judgment to the companion skills. Do not restate their content; load them.

## Companion skills — load alongside, every full build

| Moment | Skill to load |
|---|---|
| Any frontend code gets written | `frontend-design-guidelines` |
| Page-level aesthetic direction needed, or output looks generic | `design-taste` |
| No `brand.md` at project root yet | `brand-design` |
| Charts, dashboards, data displays | `dataviz` |

## Default stack (deviate only with reason)

- **Base**: Next.js + Tailwind CSS v4 + **shadcn/ui** — the base system, always.
- **Accents**: effect components pulled from shadcn-compatible registries (Magic UI, Aceternity, Kokonut, Origin UI, etc.) into the same project. Accents extend the base; they never replace it.
- **Animation**: Motion for React (`motion` package) as default; GSAP for timeline/scroll-driven cinematics; Lenis for smooth scroll.
- **Icons**: Iconsax first (user rule), Lucide as the documented fallback. See rules below.
- **Never mix base systems.** shadcn/ui + HeroUI + DaisyUI in one project produces incoherent slop. One base, one theme source, accents on top.

## Decision table — job → tool

| Job | Reach for | Reference |
|---|---|---|
| Buttons, forms, dialogs, tables, standard UI | shadcn/ui | [component-registries.md](references/component-registries.md) |
| Bento grids, marquees, hero glows, animated borders, text effects | Magic UI or Aceternity UI | [component-registries.md](references/component-registries.md) |
| Award-bait 3D/spotlight/parallax sections | Aceternity UI | [component-registries.md](references/component-registries.md) |
| Polished small components, inputs, badges | Kokonut UI, 21st.dev | [component-registries.md](references/component-registries.md) |
| Dashboards and charts | Tremor, Bklit UI (+ `dataviz` skill) | [component-registries.md](references/component-registries.md) |
| Browsing many registries at once / AI component search | 21st.dev | [component-registries.md](references/component-registries.md) |
| Theme generation/tuning for shadcn | tweakcn | [component-registries.md](references/component-registries.md) |
| Entrance choreography, stagger, modals, micro-interactions | Motion recipes | [animation-recipes.md](references/animation-recipes.md) |
| Scroll-driven scenes, pinning, timelines, text splitting | GSAP (+ ScrollTrigger) | [animation-routing.md](references/animation-routing.md) |
| Smooth/inertia scrolling | Lenis | [animation-routing.md](references/animation-routing.md) |
| Physics-feel interactive components | React Bits | [animation-routing.md](references/animation-routing.md) |
| Animated icons / vector motion assets | Lottie (dotLottie), useAnimations | [animation-routing.md](references/animation-routing.md) |
| Icons and fonts | Iconsax / Lucide, next/font | [icons-assets.md](references/icons-assets.md) |
| "Make it look like the best sites" — gather direction | Mobbin, Awwwards, Landingfolio, Godly | [inspiration-mining.md](references/inspiration-mining.md) |

## Full-page workflow (landing page, site, major screen)

1. **Brand**: check for `brand.md` at project root. Missing → run `brand-design` first. Existing → it is the source of truth for color, type, voice.
2. **Direction**: for anything user-facing, load `design-taste`; pick a page archetype and 2–3 signature moves. Optionally mine references first — see [inspiration-mining.md](references/inspiration-mining.md).
3. **Stack picks**: choose accents from the decision table. Read the matching reference file for exact install commands — never install from memory.
4. **Build**: scaffold with shadcn base + accents, under `frontend-design-guidelines` rules.
5. **Animate**: entrance choreography and micro-interactions from [animation-recipes.md](references/animation-recipes.md); scroll cinematics per [animation-routing.md](references/animation-routing.md).
6. **Polish pass**: run the `design-taste` anti-slop review against the result.

## Hard rules

- Verify install commands from the reference files; if a command fails, check the library's docs with firecrawl before improvising. Registries churn.
- Icons: **Iconsax by default** (per user CLAUDE.md), via `iconsax-reactjs` (or the framework-matching package). Lucide (`lucide-react`) is acceptable when the project already uses it or when Iconsax lacks a glyph — never mix both visibly in one view.
- Respect `prefers-reduced-motion` in every animation (recipes include the guard).
- One base component system per project. Accents must be re-themed to the project's tokens — a pasted registry component keeping its demo palette is slop.
- Compatibility floor: Tailwind v4 + React 19. Check the per-library compat notes in [component-registries.md](references/component-registries.md) before adding anything.

## References

- [component-registries.md](references/component-registries.md) — every library: what it's best at, exact install/registry command, compat notes. Read before adding any component.
- [animation-routing.md](references/animation-routing.md) — Motion vs GSAP vs React Bits vs Lenis vs Lottie: which tool for which motion job, install commands.
- [animation-recipes.md](references/animation-recipes.md) — production Motion patterns: entrance choreography, stagger, AnimatePresence modals, springs, counters, micro-interactions, jank fixes.
- [icons-assets.md](references/icons-assets.md) — icon packages and precedence rules, font loading.
- [inspiration-mining.md](references/inspiration-mining.md) — mining Mobbin/Awwwards/Landingfolio/Dribbble/Godly with firecrawl and distilling findings into a design brief.
