# Animation Recipes — Motion for React

Production patterns for the `motion` package (v13+). Import from `motion/react`:

```tsx
import { motion, AnimatePresence, useScroll, useSpring, useTransform } from "motion/react"
```

Contents: [Principles](#principles) · [Entrance choreography](#entrance-choreography) · [List stagger](#list-stagger) · [Modals & dropdowns](#modals--dropdowns-animatepresence) · [Spring presets](#spring-presets) · [Scroll-linked](#scroll-linked) · [Number counters](#number-counters) · [Micro-interactions](#micro-interactions) · [Reduced motion](#reduced-motion) · [Jank causes](#common-jank-causes)

## Principles

- Animate **transforms and opacity only** (`x`, `y`, `scale`, `rotate`, `opacity`). Animating `width`, `height`, `top`, `margin` forces layout and janks.
- One page = one choreography: elements enter in reading order, 60–120ms apart, not all at once and not in random order.
- Durations: micro-interactions 150–250ms; entrances 400–700ms; anything over 1s needs a reason.
- Easing: entrances ease-out; exits ease-in; springs for interactive elements.

## Entrance choreography

Parent orchestrates; children inherit. One variants object, reused page-wide:

```tsx
const container = {
  hidden: {},
  show: { transition: { staggerChildren: 0.08, delayChildren: 0.1 } },
}
const item = {
  hidden: { opacity: 0, y: 24 },
  show: { opacity: 1, y: 0, transition: { duration: 0.5, ease: [0.21, 0.47, 0.32, 0.98] } },
}

<motion.main variants={container} initial="hidden" animate="show">
  <motion.h1 variants={item}>Headline</motion.h1>
  <motion.p variants={item}>Subhead</motion.p>
  <motion.div variants={item}><CTAButtons /></motion.div>
</motion.main>
```

Hero first, then supporting content. For below-the-fold sections use `whileInView`:

```tsx
<motion.section
  initial={{ opacity: 0, y: 32 }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true, margin: "-80px" }}
  transition={{ duration: 0.6 }}
>
```

`once: true` always — re-triggering on every scroll pass reads as broken.

## List stagger

Same container/item pattern. For dynamic lists, key items properly and cap the visible stagger — 20 items × 80ms = 1.6s of waiting:

```tsx
transition: { staggerChildren: 0.06, delayChildren: 0.05 }
// long lists: stagger only the first ~10, rest appear with the container
custom={i} variants={{ show: (i: number) => ({ opacity: 1, y: 0, transition: { delay: Math.min(i * 0.06, 0.6) } }) }}
```

## Modals & dropdowns (AnimatePresence)

Exit animations require `AnimatePresence` around the conditional:

```tsx
<AnimatePresence>
  {open && (
    <>
      <motion.div key="backdrop" className="fixed inset-0 bg-black/50"
        initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} />
      <motion.div key="panel" className="fixed inset-x-0 bottom-0 sm:inset-auto sm:top-1/2 sm:left-1/2"
        initial={{ opacity: 0, scale: 0.96, y: 8 }}
        animate={{ opacity: 1, scale: 1, y: 0 }}
        exit={{ opacity: 0, scale: 0.98, y: 4 }}
        transition={{ type: "spring", stiffness: 500, damping: 35 }} />
    </>
  )}
</AnimatePresence>
```

Exit faster than enter (users already decided to leave). Dropdowns: `scale: 0.95 → 1` with `transformOrigin` at the trigger edge, 150ms.

## Spring presets

| Feel | Config | Use for |
|---|---|---|
| Snappy UI | `{ type: "spring", stiffness: 500, damping: 35 }` | modals, dropdowns, toggles |
| Gentle | `{ type: "spring", stiffness: 170, damping: 26 }` | cards, page elements |
| Bouncy | `{ type: "spring", stiffness: 400, damping: 18 }` | playful CTAs, mascots — sparingly |
| Draggy | `{ type: "spring", stiffness: 300, damping: 30, mass: 0.8 }` | drag/swipe release |

## Scroll-linked

```tsx
const { scrollYProgress } = useScroll()               // page progress bar
const scaleX = useSpring(scrollYProgress, { stiffness: 100, damping: 30 })

const { scrollYProgress: p } = useScroll({ target: ref, offset: ["start end", "end start"] })
const y = useTransform(p, [0, 1], [40, -40])          // parallax drift
```

Subtle parallax (±40px) on hero media earns polish; large parallax on text hurts readability. For pinned scenes and scrubbed timelines, switch to GSAP — see animation-routing.md.

## Number counters

```tsx
import { animate, useMotionValue, useTransform } from "motion/react"
const count = useMotionValue(0)
const rounded = useTransform(count, v => Intl.NumberFormat().format(Math.round(v)))
useEffect(() => { const c = animate(count, target, { duration: 1.2, ease: "easeOut" }); return c.stop }, [target])
return <motion.span>{rounded}</motion.span>
```

Trigger with `whileInView`, run once. Format with the project's number rules.

## Micro-interactions

```tsx
<motion.button whileHover={{ scale: 1.02 }} whileTap={{ scale: 0.97 }}
  transition={{ type: "spring", stiffness: 500, damping: 35 }} />
```

- Hover states 150–200ms; tap feedback is mandatory on anything clickable.
- Icon buttons: rotate/translate the icon 2–4px on hover, not the whole button.
- Cards: lift with `y: -4` + shadow token change, never `scale` on text-heavy cards (blurs text mid-transition).

## Reduced motion

Every page honors the OS setting:

```tsx
import { useReducedMotion } from "motion/react"
const reduce = useReducedMotion()
const item = { hidden: { opacity: 0, y: reduce ? 0 : 24 }, show: { opacity: 1, y: 0 } }
```

Fade-only is the reduced fallback; never disable feedback entirely.

## Common jank causes

1. **`layout` prop on parent AND children** — double-measuring jitters. Put `layout` on the element that changes, not the whole tree.
2. Animating layout properties (`height: "auto"` toggles) — measure and animate `max-height`/`grid-template-rows`, or use `layout` on the single element.
3. Staggering `initial={{ opacity: 0 }}` server-rendered content — flash of hidden page if JS is slow; keep critical text visible and animate decoration.
4. `whileInView` without `once: true` — replaying entrances on scroll-up.
5. Springs on `opacity` — springs overshoot; opacity overshoot flickers. Use duration easing for opacity.
6. Missing `key` inside `AnimatePresence` — exit animations silently skip.
