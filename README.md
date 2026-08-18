# World Coffee Atlas ☕

An interactive, editorial-style atlas of the world's coffee — origins, varieties, processing methods, flavour and brewing — mapped across the tropical coffee belt.

**Live site:** [https://lustrous-peony-d2a063.netlify.app/](https://lustrous-peony-d2a063.netlify.app/)

---

## What this is

World Coffee Atlas is a single-page reference site covering coffee the way an atlas covers geography: by origin, by variety, by process, and by cup. It's built as a dependency-free, single-file web app — `index.html` contains the markup, styling, data, and application logic — with GSAP loaded from a CDN for motion.

All content is editorial, not commercial: the site describes itself as *"a reference, not a shop,"* and every dataset is attributed to a real source (see [Data & sources](#data--sources) below).

## Features

- **47 regional coffee profiles** across **25 producing countries**, each with variety, processing method, roast, altitude, harvest window, tasting notes, and an editorial 1–10 sensory rating (acidity, body, sweetness, aroma).
- **Explore / database view** — filter by continent, species, processing method, roast, altitude, and flavour family; sort by name, altitude, acidity, or body; full-text search.
- **Origins map** — a real world map (actual coastline geometry, not a placeholder grid) plotting every producing country by latitude/longitude across the coffee belt, with hover/focus tooltips showing each country's entry count, altitude range, cultivars, and dominant process.
- **Variety encyclopedia** — lineage, parentage, plant characteristics, yield, disease resistance, and flavour for major arabica/robusta cultivars (Typica, Bourbon, Geisha, SL28, Pacamara, Castillo, and more).
- **Processing lab** — washed, natural, honey, anaerobic, carbonic maceration, wet-hulled, and experimental methods, each broken into an interactive post-harvest stage timeline.
- **Brewing guide** — grind, ratio, temperature, and step-by-step method for espresso, V60, Chemex, French press, AeroPress, moka pot, Turkish, cold brew, siphon, and more, each paired with a matching coffee.
- **Interactive flavour wheel** — nine sensory families and 82 descriptors (structured after the SCA/WCR flavour wheel), click-through to matching coffees.
- **Compare tool** — put up to four coffees side by side across origin, process, altitude, and sensory profile.
- **"Find your coffee" quiz** — a short questionnaire that recommends a coffee from the atlas.
- **Coffee history timeline** — from pre-1400s Ethiopia to modern controlled-fermentation processing.
- **Content editor (`#/admin`)** — add, edit, publish/unpublish, or remove entries; changes persist locally and can be reset back to the original dataset.
- **Command palette search** (⌘K / Ctrl+K or `/`) across coffees, origins, varieties, and flavour notes.
- **Light/dark theme** with persisted preference.
- **Motion layer** — GSAP-driven hero entrance animation, staggered scroll reveals, magnetic button hover, and route-change transitions; everything respects `prefers-reduced-motion` and degrades gracefully to a CSS-only fallback if the GSAP CDN is unreachable.
- Fully responsive, keyboard-accessible (ARIA roles/labels throughout, focus states, semantic routing).

## Tech stack

- **Vanilla HTML/CSS/JavaScript** — no build step, no framework, no bundler. The entire app lives in `index.html`.
- **Hash-based client-side router** (`#/explore`, `#/coffee/:id`, `#/origins/:slug`, etc.) with a small `view()`/`render()`/`wire()` cycle that re-renders the `#app` container and re-binds event listeners on every navigation.
- **Canvas 2D** for procedurally generated (deterministic, seeded) coffee-bean artwork and the animated hero background.
- **Inline SVG** for the world map (real land geometry, equirectangular projection) and the flavour wheel.
- **[GSAP](https://gsap.com/)** (via CDN) for scroll reveals, hero entrance, magnetic hover, and page transitions.
- **Google Fonts** — Cormorant Garamond (serif/display), Inter (body), JetBrains Mono (labels/meta).
- A tiny in-memory **store layer** (`Store`) shaped like a REST/Prisma-style API, so swapping in a real backend later wouldn't require UI changes. Persistence for the admin editor uses the browser's `window.storage` (falls back silently to session-only if unavailable).

## Data & sources

Every entry is a **regional profile**, not a claim about a specific farm or lot — the UI labels sensory scores as editorial estimates. Sourcing is attributed throughout to:

- [Specialty Coffee Association / World Coffee Research](https://sca.coffee/research/coffee-tasters-flavor-wheel) — flavour wheel
- [World Coffee Research](https://varieties.worldcoffeeresearch.org/) — arabica variety catalogue
- [International Coffee Organisation](https://www.ico.org/) — trade & producing-country statistics
- [FAOSTAT](https://www.fao.org/faostat/) — crop production data
- [Coffee Quality Institute](https://www.coffeeinstitute.org/) — processing & post-harvest guidance

World map land geometry is derived from [Natural Earth](https://www.naturalearthdata.com/) 110m land data (public domain), reprojected to match the app's coordinate system.

## Project structure

```
world-coffee-atlas/
├── index.html   # everything: markup, CSS, data, router, and app logic
└── README.md
```

There is intentionally no `package.json`, build tooling, or server — it's a static file.

## Running locally

No install step required.

```bash
git clone https://github.com/LavyaS/world-coffee-atlas.git
cd world-coffee-atlas
python3 -m http.server 8080
# then open http://localhost:8080/index.html
```

Or just open `index.html` directly in a browser (some features that use `window.storage` for persistence may be limited when opened via `file://` rather than served over HTTP).

## Deployment

The site is deployed on [Netlify](https://www.netlify.com/) and auto-deploys from the `main` branch:

**[https://lustrous-peony-d2a063.netlify.app/](https://lustrous-peony-d2a063.netlify.app/)**

Since it's a static single HTML file with no build step, deploying anywhere that serves static files (Netlify, Vercel, GitHub Pages, S3, etc.) works with zero configuration.

## Disclaimer

This is an editorial reference project, not a coffee shop or commercial storefront. No farms, producers, or specific cupping scores are represented as real; sensory values are clearly labelled as editorial estimates in the UI.
