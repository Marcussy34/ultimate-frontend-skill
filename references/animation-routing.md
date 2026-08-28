# Animation Routing

Which motion tool for which job. Verified 2026-08-28 (npm versions + live docs). Recipes for the Motion patterns live in [animation-recipes.md](animation-recipes.md).

## Routing table

| Job | Tool | Why |
|---|---|---|
| Entrances, stagger, modals, hover/tap, layout transitions | **Motion** | React-native API, springs, AnimatePresence |
| Scroll-driven scenes: pinning, scrubbing, multi-element timelines, text splitting | **GSAP + ScrollTrigger** | Timeline control Motion can't match |
| Smooth/inertia scrolling | **Lenis** | Purpose-built, pairs with both |
| Pre-built animated components (aurora, particles, sliding numbers) | React Bits / Animate UI | Install, don't rebuild — see component-registries.md |
| Vector motion assets (hero illustrations, loaders) | dotLottie | Designer-made motion at runtime |
| Animated micro icons (menu↔close, heart) | Animate UI icons; useAnimations (legacy) | Ready-made icon verbs |

One scroll system per page. Never run GSAP ScrollTrigger and Motion scroll animations on the same scroll container.

## Motion (default)

```bash
npm install motion        # v13.x
```

```tsx
import { motion, AnimatePresence } from "motion/react"
// in React Server Components: import * as motion from "motion/react-client"
```

`framer-motion` is the legacy package — uninstall it and swap imports when migrating. Choose Motion when animation state lives in React (props, presence, gestures). Full patterns: [animation-recipes.md](animation-recipes.md).

## GSAP (scroll cinematics)

**Licensing: 100% free** — "GSAP is now 100% free for all users, thanks to Webflow's support", including the formerly Club-only plugins (gsap.com/pricing). No license gymnastics needed.

```bash
npm install gsap @gsap/react     # gsap 3.15.x + useGSAP hook
```

```tsx
import { useGSAP } from "@gsap/react"
import gsap from "gsap"
import { ScrollTrigger } from "gsap/ScrollTrigger"
gsap.registerPlugin(ScrollTrigger, useGSAP)

useGSAP(() => {
  gsap.timeline({ scrollTrigger: { trigger: ref.current, start: "top top", end: "+=200%", scrub: true, pin: true } })
    .from(".panel-1", { yPercent: 40, opacity: 0 })
    .to(".panel-1", { scale: 0.9, opacity: 0 })
}, { scope: ref })
```

Choose GSAP when the scroll position IS the timeline (scrub/pin), for choreographed multi-element sequences, or for split-text reveals. Use `useGSAP` (not bare `useEffect`) — it handles cleanup. Respect `prefers-reduced-motion` via `gsap.matchMedia()`.

## Lenis (smooth scroll)

```bash
npm install lenis         # v1.3.x — old @studio-freight/lenis + react-lenis are deprecated
```

```tsx
import { ReactLenis, useLenis } from "lenis/react"
import "lenis/dist/lenis.css"
```

When combining with ScrollTrigger, drive ScrollTrigger updates from Lenis's raf loop (documented pattern in both libraries). Skip smooth scroll on dense dashboard/app UIs — it belongs on marketing/narrative pages.

## Lottie / dotLottie

```bash
npm install @lottiefiles/dotlottie-react    # v0.19.x
```

```tsx
import { DotLottieReact } from "@lottiefiles/dotlottie-react"
<DotLottieReact src="/hero.lottie" loop autoplay />
```

Source assets: lottiefiles.com marketplace or designer exports. Prefer `.lottie` over `.json` (smaller).

## useAnimations (micro icons — legacy)

~30 ready-made animated icon verbs (menu, heart, bookmark, loading) at useanimations.com. **Unmaintained**: `react-useanimations` last published Dec 2022, React 19 untested. Prefer Animate UI's animated icons or dotLottie assets; reach for this only when its exact icon verb is irreplaceable.
