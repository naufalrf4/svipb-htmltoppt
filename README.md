<div align="center">

<img src="./assets/banner.svg" alt="HTML Slidedeck" width="100%" />

<p>
  <a href="#quickstart"><img src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" alt="Vite"></a>
  <a href="#quickstart"><img src="https://img.shields.io/badge/Tailwind-v4-38BDF8?logo=tailwindcss&logoColor=white" alt="Tailwind"></a>
  <img src="https://img.shields.io/badge/License-MIT-1E3A8A" alt="MIT">
  <img src="https://img.shields.io/badge/PDF-A4%20Landscape-3B82F6" alt="PDF export">
</p>

<h3>Write slides as HTML. Present them. Export one page per slide.</h3>

<p>A modular deck template where every slide is a small HTML fragment, the design lives in CSS tokens, and a single manifest controls the running order.</p>

</div>

---

## Why this exists

Most slide tools trade control for convenience. You fight a WYSIWYG editor, themes are locked behind menus, and version control is hopeless. This template flips that. Slides are plain HTML you can diff in git, the design system is a handful of CSS variables, and presenting or exporting to PDF needs no extra tooling.

It is built for people who already think in markup and want their decks to live next to their code.

## What you get

- **Data-driven slides.** One fragment per slide in `public/slides`, ordered by `public/manifest.json`. Reorder a deck by editing one array.
- **Present mode.** Fullscreen, scroll locked, arrow-key navigation, per-slide reveal animations that re-trigger on each visit.
- **Print to PDF.** `Ctrl+P` produces one A4 landscape page per slide. No screenshots, no stitching.
- **Themeable in seconds.** Three themes ship in `tokens.css`. Swap one word in the manifest or add your own palette.
- **Tailwind v4 under the hood.** Components are defined with `@apply` against design tokens, so utilities and the design system stay in sync.
- **No runtime dependencies in the deck.** Fonts and icons are bundled locally. Nothing phones home.

## Quickstart

```bash
git clone https://github.com/naufalrf4/html-slidedeck.git
cd html-slidedeck
npm install
npm run dev
```

Open the URL Vite prints (default `http://localhost:5173`). Edit any file in `public/slides` and the page reloads instantly.

```bash
npm run build     # bundle to dist/
npm run preview   # serve the production build locally
```

## Project structure

```
html-slidedeck/
├─ index.html              entry shell, loads the engine
├─ vite.config.js          Vite + Tailwind plugin
├─ public/
│  ├─ manifest.json        deck title, theme, slide order
│  ├─ icons.svg            shared SVG icon sprite
│  └─ slides/              one HTML fragment per slide
├─ src/
│  ├─ main.js             loader, reveal, present mode, nav
│  ├─ main.css            Tailwind entry + font and token imports
│  └─ styles/
│     ├─ tokens.css       design tokens, themes, Tailwind @theme
│     └─ components.css   base layer and component classes via @apply
└─ assets/
   └─ banner.svg          README artwork
```

## Add a slide

1. Create `public/slides/14-myslide.html` with a `.slide` section:

```html
<section class="slide">
  <div class="pad">
    <div class="topbar reveal d1">
      <div class="kicker">Section</div>
      <div class="num">14</div>
    </div>
    <div class="l-split">
      <div class="col">
        <h2 class="reveal d2">Your heading</h2>
        <p class="lead reveal d3">Supporting copy for the point you are making.</p>
      </div>
      <div class="col reveal d4">
        <div class="tile"><h3>Detail</h3><p>Short explanation.</p></div>
      </div>
    </div>
    <div class="foot reveal d5">
      <span>ACME</span>
      <span class="pg" data-pagenum></span>
    </div>
  </div>
</section>
```

2. Register it in `public/manifest.json` wherever it should appear in the order.

Page numbers fill in automatically through the `data-pagenum` attribute. The `reveal` plus `d1` to `d8` classes stagger the entrance animation.

## Build it with AI

This template is designed to be driven by an AI coding agent. The repository ships with an [AGENTS.md](./AGENTS.md) that teaches an agent the structure, the rules, and the prompting recipes, so you can describe slides in plain language and let the agent write the markup.

A [CLAUDE.md](./CLAUDE.md) is also included for Claude based tools. It simply points at the same guide, so both pick up identical instructions.

Once an agent has read the guide, prompts like these work well:

- "Add an l-steps slide titled Rollout with four steps."
- "In [public/slides/04-stat.html](./public/slides/04-stat.html), change the three stats to 98, 12, and 4."
- "Add a theme called slate with a cool gray surface and a blue primary."
- "Make the cover headline shorter and swap the chips for two badges."

The agent keeps to the design tokens and component classes, so AI generated slides match the rest of the deck instead of drifting into one-off styles.

## Layouts and components

Layouts set the slide skeleton: `l-cover`, `l-split`, `l-grid`, `l-statrow`, `l-timeline`, `l-divider`, `l-agenda`, `l-steps`, `l-compare`, `l-quote`, `l-qna`, `l-table`, `l-media`.

Components fill them in: `stat`, `tile`, `infocard`, `agenda-item`, `step`, `node`, `badge`, `tier`, `phase`, `chip`, `iconchip`, `quote-text`, `compare-col`, `dtable`, `imgph`.

Everything is sized in container-query units, so type and spacing scale with the slide rather than the viewport. A slide looks identical in the gallery, in present mode, and on the printed page.

## Theming

Themes are blocks of CSS variables in `src/styles/tokens.css`, exposed to Tailwind through `@theme`. To switch, set the theme name in the manifest:

```json
{ "title": "My Deck", "theme": "midnight" }
```

Three ship by default: `light` (navy on white), `midnight` (dark), and `editorial` (warm paper). To create your own, copy a `[data-theme="..."]` block, rename it, and adjust the palette. Because components reference tokens through Tailwind utilities like `bg-surface` and `text-primary`, one block restyles the entire deck.

## Export to PDF

Press `Ctrl+P` (or `Cmd+P`) and choose Save as PDF. The print stylesheet forces A4 landscape and one slide per page, hides the toolbar, and flattens animations so every slide prints fully revealed. For best results, enable Background graphics in the print dialog.

## License

MIT. Use it for anything, including commercial work. See [LICENSE](./LICENSE).
