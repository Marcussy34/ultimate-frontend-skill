# Icons & Assets

## Icon precedence (user rule — CLAUDE.md)

1. **Iconsax** (iconsax.io) — the default for all icons. React package: `iconsax-reactjs` (`iconsax-react` is unmaintained — last publish May 2022 — use it only if the repo already depends on it). Lusaxweb's official npm `iconsax` ships a framework-agnostic `<iconsax-icon>` web component. Flutter: `iconsax-flutter`.

```bash
npm install iconsax-reactjs
```

```tsx
import { Home2, Setting2, SearchNormal1 } from "iconsax-reactjs"
<Home2 size={20} variant="Linear" />   // variants: Linear | Outline | Bold | Bulk | Broken | TwoTone
```

2. **Lucide** (`lucide-react`) — acceptable ONLY when the project already uses it (it ships with shadcn/ui blocks) or when Iconsax lacks the glyph. Never mix Iconsax and Lucide visibly in the same view — pick per surface, keep stroke weights consistent.

```tsx
import { ChevronRight } from "lucide-react"
<ChevronRight className="size-4" strokeWidth={2} />
```

## Icon craft rules

- One variant family per surface (e.g. all `Linear`, or all `Bold`) — mixing variants reads as slop.
- Size with tokens: 16 inline, 20 buttons/nav, 24 feature rows. Match optical size to adjacent text cap-height.
- Color via `currentColor`/text token so themes work; never hardcode icon hex.
- shadcn components arriving with Lucide icons: swap to Iconsax during re-theming unless the surface is already Lucide.

## Fonts

- Next.js: load via `next/font` (self-hosted, zero layout shift). Follow `brand.md` for families; if none, run `brand-design` first.

```tsx
import { Inter, Instrument_Serif } from "next/font/google"
const inter = Inter({ subsets: ["latin"], variable: "--font-sans" })
```

- Expose fonts as CSS variables and map them in Tailwind theme config. Two families max: one for display, one for body. Variable fonts preferred.

## Motion assets

- Animated vector assets (hero illustrations, loaders): dotLottie via `@lottiefiles/dotlottie-react` — see animation-routing.md.
- Micro animated icons (menu↔close, heart burst): Animate UI's icon set first; useAnimations (useanimations.com) has more verbs but is unmaintained since 2022 — see animation-routing.md.
