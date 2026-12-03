# Bonzi — coming soon

Single-screen "coming soon" page for Bonzi, built from the approved Figma design
(desktop 1280×782, mobile 393×852).

Live: <https://bonzi.pt> (Cloudflare Worker with static assets)

## Stack

| | |
|---|---|
| Framework | Astro 7, `output: "static"` (no adapter needed) |
| Styling | Tailwind v4 via `@tailwindcss/vite` |
| Type | Overused Grotesk (variable, self-hosted, SIL OFL 1.1) |
| Hosting | Cloudflare Pages |

## Commands

```sh
npm install
npm run dev        # http://localhost:4321
npm run build      # → dist/
npm run preview    # serve dist/
```

Astro's background dev server is preferred here:

```sh
npx astro dev --background
npx astro dev status
npx astro dev stop
```

## Structure

```
public/fonts/          OverusedGrotesk-VF.woff2 + LICENSE.txt
public/favicon.svg     Bonzi wordmark
public/og.png          1200×630 social card
src/layouts/Base.astro head, SEO, OG/Twitter, font preload
src/pages/index.astro  the page: header, headline, footer
src/components/BonziLogo.astro   inline SVG, currentColor
src/components/LisbonClock.astro live Europe/Lisbon clock
src/styles/global.css  @font-face + design tokens
```

## Design fidelity

Type sizes are derived from the font's measured cap-height ratio (0.66em) and
advance widths, not eyeballed. Measured against the Figma exports the build
matches within ~1px:

- headline cap height 134.5px @1280 wide, 57px @393 wide
- tracking −0.0375em, line-height 0.845
- brand lime `#f0f880`, ink `#000`

The page scales the headline with `vw` between breakpoints and caps it at the
design size, so 4K screens don't produce absurd type.

Deliberate deviation: the headline and footer sentence are geometrically
centred. In the Figma file they sit ~1.3% left of centre (roughly 17px at
1280px), which reads as an export/optical nudge rather than intent.

## Editing

- **Copy** — `src/pages/index.astro`. Desktop shows `© BONZI` and the
  `BOUTIQUE FILM / PRODUCTION COMPANY` block; mobile hides both, matching the
  mobile design.
- **Colours, fonts** — the `@theme` block in `src/styles/global.css`.
- **Clock** — `src/components/LisbonClock.astro`, formatted with
  `Intl.DateTimeFormat` pinned to `Europe/Lisbon` and `hourCycle: "h23"`.
  Renders `--:--:--` server-side, then fills in on load so layout never shifts.
  Right-aligned, so the shorter string keeps the same right margin as the design.

## Deploy (Cloudflare Workers, static assets)

Repo: `github.com/mitchy53/Bonzi-Website`
Live: `https://bonzi.pt` (canonical; `www.bonzi.pt` redirects here)
Preview: `https://bonzi-website.mitchelliyobe.workers.dev`

| Setting | Value |
|---|---|
| Framework preset | Astro |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Env var | `NODE_VERSION=24` |

Pushes to `main` deploy to production. Custom domain attaches under the Worker's
**Settings → Domains & Routes → Add custom domain**, once the domain's DNS zone
is active in the same Cloudflare account.

## Font licence

Overused Grotesk © 2023–2026 Bao Nguyen / RandomMaerks, SIL Open Font License
1.1. Full text in `public/fonts/LICENSE.txt`. The licence permits commercial
use and self-hosting; keep the licence file with the font.
