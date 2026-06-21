# AGENTS.md

Guidance for AI agents working in this repository. Keep changes small, verify in the browser, and respect the structure below.

## What this is

A modular HTML slide deck. Each slide is a standalone fragment in [public/slides](./public/slides). The running order lives in [public/manifest.json](./public/manifest.json). The engine in [src/main.js](./src/main.js) fetches the manifest, injects every fragment, fills page numbers, and wires reveal animations, navigation, and present mode.

## Where things live

- Slide content: [public/slides](./public/slides), one `.slide` section per file.
- Deck order, title, theme: [public/manifest.json](./public/manifest.json).
- Design tokens and themes: [src/styles/tokens.css](./src/styles/tokens.css).
- Layout and component classes: [src/styles/components.css](./src/styles/components.css).
- Icons: [public/icons.svg](./public/icons.svg), referenced with `<use href="#i-name"/>`.
- Engine logic: [src/main.js](./src/main.js).
- Style entry: [src/main.css](./src/main.css).

## Core rules

1. Do not write inline color, font, or spacing values when a token or component class already exists. Reach for `tokens.css` and `components.css` first.
2. Sizing uses container-query units (`cqw`, `cqh`) so slides scale with the deck. Keep new styles in those units, not `px` or `rem`, except for fixed chrome like the toolbar.
3. Components are defined with Tailwind `@apply` inside `@layer components`. When a value is a CSS variable, use the length hint: `text-[length:var(--fs-h2)]`, not `text-[var(--fs-h2)]`.
4. Every slide ends with a `.foot` containing a `data-pagenum` span. Do not hardcode page numbers.
5. Use `reveal` plus `d1` through `d8` for staggered entrance animation. Higher numbers reveal later.
6. No decorative blobs, rings, or colored border bars. Keep slides clean.
7. Icons come from the sprite. Add new symbols to [public/icons.svg](./public/icons.svg) rather than inlining `<path>` per slide.

## Adding or editing a slide

1. Copy an existing fragment in [public/slides](./public/slides) that uses the layout you want.
2. Edit the content. Keep the outer `<section class="slide"><div class="pad">` wrapper.
3. Register the file in [public/manifest.json](./public/manifest.json) at the right position.
4. Reload the dev server and confirm the slide fits with no overflow.

## Layouts

`l-cover`, `l-split`, `l-grid`, `l-statrow`, `l-timeline`, `l-divider`, `l-agenda`, `l-steps`, `l-compare`, `l-quote`, `l-qna`, `l-table`, `l-media`. Read [src/styles/components.css](./src/styles/components.css) for the grid each one sets up before inventing a new layout.

## Components

`stat`, `tile`, `infocard`, `agenda-item`, `step`, `node`, `badge`, `tier`, `phase`, `chip`, `iconchip`, `quote-text`, `compare-col`, `dtable`, `imgph`. Prefer composing these over new markup.

## Theming

Add a `[data-theme="name"]` block in [src/styles/tokens.css](./src/styles/tokens.css), then set `"theme": "name"` in the manifest. Do not restyle components per theme. Adjust tokens only.

## Verify before done

- Run the dev server and load the deck.
- Check the changed slides for content overflow against the slide box.
- Test present mode: enter fullscreen, navigate with arrows, exit with Escape.
- For layout changes, confirm the print preview still produces one A4 landscape page per slide.

## Prompting recipes

- New slide: name the layout, the heading, and the supporting items. Example: "Add an l-steps slide titled Rollout with four steps."
- Restyle: change tokens, not components. Example: "Make the accent color teal in the light theme."
- New theme: "Add a theme called slate with a cool gray surface and blue primary."
- Content edit: reference the file. Example: "In [public/slides/04-stat.html](./public/slides/04-stat.html), change the three stats to 98, 12, and 4."
