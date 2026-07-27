# Tech Landscape

*Last Updated: 2026-07-10*

## Runtime

| Layer | Technology | Notes |
|-------|-----------|-------|
| Language | HTML + vanilla JavaScript (ES modules) | No TypeScript in content files |
| UI framework | **React** (loaded by dc-runtime from `support.js`) | Accessed via `window.React` / `window.ReactDOM` |
| Page framework | **dc-runtime** (custom, compiled with Bun) | Source lives in `dc-runtime/src/*.ts` (not in this folder — compiled output is `support.js`) |
| Fonts | Google Fonts CDN | Spectral (serif), Space Grotesk (sans), IBM Plex Mono |
| Hosting | Static file / any HTTP server | No server-side logic |

## dc-runtime

`support.js` is a **generated, pre-compiled bundle** — the comment at the top reads:
> `GENERATED from dc-runtime/src/*.ts — do not edit. Rebuild with cd dc-runtime && bun run build.`

The `dc-runtime` source directory is **not** present in this folder. `support.js` is the compiled artifact that ships with the site.

Key dc-runtime concepts used in this project:
- `<x-dc>` — wraps the template body
- `{{ expr }}` — interpolation (evaluates an expression from `renderVals()`)
- `<sc-for list="{{ arr }}" as="item">` — list rendering
- `<sc-if value="{{ bool }}">` — conditional rendering
- `DCLogic` — base class for the component; subclassed inline in `<script data-dc-script>`
- `renderVals()` — returns the reactive data object that feeds template bindings

## `image-slot.js`

A separate custom web component for drag-and-drop image placeholders (part of the "omelette" design-canvas scaffold). Not actively used in the rendered HTML — present as a utility.

## No build step for content

To update publications, copy, or plain-language summaries: edit the content files directly. No compilation, no bundler, no `npm install` needed for day-to-day content work.

See [onboarding.md](onboarding.md) for how to run the site locally.
