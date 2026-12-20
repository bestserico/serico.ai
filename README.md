# serico.ai

Source of [serico.ai](https://serico.ai/), Serico's personal homepage. The English page is at
[`/`](https://serico.ai/) and the Chinese page at [`/zh/`](https://serico.ai/zh/) ([中文](https://serico.ai/zh/)).
Both pages are rendered by the same component; their words come from `src/copy.ts`.

## Stack

- [Astro](https://astro.build/) static site (`astro` 7.4.12), plain TypeScript in the browser, no UI framework.
- Fonts are self-hosted through [Fontsource](https://fontsource.org/): Bodoni Moda (the name Serico only),
  DM Serif Display (large type) and Hanken Grotesk (body text). They are served from the site itself.
- Published to GitHub Pages on the custom domain `serico.ai`.

## Run locally

Requires Node.js 22.23.4 or later (`engines` in `package.json`).

```sh
git clone https://github.com/bestserico/serico.ai.git
cd serico.ai
npm ci
npm run dev       # local dev server
npm run build     # static build into dist/
npm run preview   # serve the built dist/
```

## Project layout

| Path | What it is |
| --- | --- |
| `src/copy.ts` | Every word shown on the site, once per language. Change wording here only. |
| `src/pages/index.astro`, `src/pages/zh/index.astro` | The two pages; each renders `Page` with its language. |
| `src/components/Page.astro` | The page layout, its styles, and the script that starts the moving parts. |
| `src/layouts/Base.astro` | `<head>`: title, description, canonical and `hreflang` links, Open Graph and X cards, font faces. |
| `src/styles/global.css` | Site-wide styles. |
| `src/scripts/sky.ts` | Light over the opening painting: sparks along the ribbons, stars, lanterns, city glow. |
| `src/scripts/caravan.ts` | The caravan that walks the road in the opening painting. |
| `src/scripts/caravan/*.json` | Route, body and patch data for the caravan. |
| `src/scripts/silk.ts` | The thread that draws itself down the page as you scroll. |
| `src/scripts/hint.ts` | The language suggestion under the language link. |
| `public/hero/` | Opening paintings (wide and tall) and the caravan sprites. |
| `public/art/` | The two paintings further down the page (wide and tall versions). |
| `public/cover/` | Demo video and its poster, one per language. |
| `public/og/` | Link-preview cards (1200×630), one per language. |
| `astro.config.mjs` | Site URL and the `/en` redirect. |

## How it works

**Opening scene.** A painted picture (a wide one, and a tall one for portrait screens) sits under a
canvas. `sky.ts` maps positions in the picture's own coordinates onto the screen the same way CSS
`object-fit: cover` places it, and draws moving light on top. `caravan.ts` draws on the same canvas
in the same animation frame: the camels' bodies are cut from the painting and only the legs are
drawn. Positions of the text are measured on the page so the caravan keeps clear of the words; if
there is no room, the painted caravan is left as it is.

**Silk thread.** `silk.ts` looks for a route down the page that touches no text block, video or
button (a dynamic-programming search on a coarse grid), fits a smooth curve through points on that
route, and reveals it as the visitor scrolls. It is recomputed only when the width changes or a late
font moves the page. On narrow screens with no free route, only the short line at the end is drawn.

**Motion.** The opening animation and the demo video each have a pause button, and both run only
while they are on screen. With `prefers-reduced-motion: reduce` nothing moves on its own and the
thread is shown in full.

**Language hint.** When the browser's preferred language (`navigator.languages`) is the other one
the site offers, `hint.ts` shows a one-line note under the language link. It never redirects.
Closing the note, pressing Esc, or choosing a language by hand stores `serico:lang-hint` in
`localStorage`, and the note is not shown again in that browser.

**`/en/` redirect.** English used to live at `/en/`. `astro.config.mjs` redirects `/en` to `/`;
with static output Astro writes `dist/en/index.html` as a meta-refresh page.

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site with
`withastro/action` and publishes it with `actions/deploy-pages`. It can also be run by hand from
the Actions tab. The custom domain is set in the repository's Settings > Pages.
