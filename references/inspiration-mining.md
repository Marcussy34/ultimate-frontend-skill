# Inspiration Mining → Design Brief

Turn "make it look award-winning" into a concrete direction. Use the `firecrawl` skill for all fetching (user rule). Never paste raw scrapes into the build context — distill first.

## Sources — what each is for

| Source | Best for | Access notes |
|---|---|---|
| **Awwwards** (awwwards.com) | Cutting-edge full sites, motion-heavy, award language | Free to browse; scrape winner lists + site pages for structure notes |
| **Recent.design** (recent.design — formerly Godly; godly.website redirects there) | Curated minimal/astonishing web design, fast to scan | Free, highly scrapeable |
| **Curated.design** | 2,200+ tagged live production sites, filterable by style | Free browse, highly scrapeable; paid tier adds a sections library |
| **Landingfolio** (landingfolio.com) | Landing pages by section type (hero, pricing, FAQ) | Free browsing; component code sits behind the paid All-Access tier |
| **Mobbin** (mobbin.com) | Real app/product UI flows and patterns | Largely paywalled screenshots — use for flow/pattern names, not scraping |
| **Dribbble** (dribbble.com) | Visual style, color, typography moods | Image-heavy; scrape titles/tags for vocabulary, view images via browser when needed |

## Workflow

1. **Scope the ask**: product type + audience + one adjective the user wants (e.g. "trustworthy fintech", "playful dev tool").
2. **Sweep 2 sources, max ~6 pages** (firecrawl search or scrape). More is procrastination:

```bash
firecrawl search "awwwards site of the day <product-type>" --limit 5
firecrawl scrape https://recent.design --formats markdown
```

3. **Extract per reference site** (3–5 sites): layout archetype, nav treatment, hero composition, palette family, type pairing character, motion character (what moves and how much), one signature move worth stealing.
4. **Distill into a design brief** (the only artifact that enters the build context):

```md
## Design Brief — <project>
- Archetype: <e.g. centered narrative landing / dense product grid>
- Palette direction: <family + accent strategy>  (feeds brand-design if no brand.md)
- Type direction: <display character + body>
- Motion character: <e.g. calm fades + one cinematic scroll scene>
- Signature moves (max 3): <specific, e.g. "marquee logos", "bento feature grid", "hero gradient mesh">
- Anti-goals: <what nearby competitors do that we avoid>
```

5. **Hand off**: brief → `design-taste` for direction/judgment → registry picks from component-registries.md that implement the signature moves.

## Rules

- Steal structure and confidence, never pixels: no copying a specific site's palette + layout + type together.
- 3 signature moves maximum per page. Award sites earn "astonishing" with one or two committed ideas, not ten effects.
- Cite which reference inspired which move in the brief — makes review discussions concrete.
