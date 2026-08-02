# Patterns

*Last Updated: 2026-08-02*

## SEO / social metadata

Because the page body is client-side rendered by dc-runtime (React), the raw HTML a crawler first
sees is nearly empty. All discovery metadata therefore lives in the **static `<head>`** of
`index.html` (outside `<x-dc>`/`<helmet>`, so it is present without running JS): `<title>`, meta
description/keywords/robots, `<link rel="canonical">`, Open Graph + Twitter card tags, and a
JSON-LD `Person` schema whose `sameAs` links the site to ORCID / ResearchGate / Google Scholar.
`robots.txt` and `sitemap.xml` at the repo root support crawler discovery. Note the `<helmet>` block
inside `<x-dc>` is JS-rendered and thus unsuitable for crawler-critical tags.

## Templating — dc-runtime

All dynamic values flow through `renderVals()` → template bindings. The template uses:
- `{{ expr }}` — interpolate a value (string, number, or React node)
- `<sc-for list="{{ arr }}" as="item" hint-placeholder-count="N">` — render a list; placeholder count controls shimmer skeletons during streaming
- `<sc-if value="{{ bool }}" hint-placeholder-val="{{ false }}">` — conditional; placeholder hint sets the "assumed" value before data arrives
- `style-hover="..."` — dc-runtime inline hover style (not standard CSS)

## Bilingual i18n (EN / DE)

Language is stored in `state.lang` and persisted to `localStorage` (`pb_lang`). `_content()` and `_steps()` return objects keyed by `'en'` and `'de'`. `renderVals()` selects the active language: `const c = content[lang] || content.en`. Language switcher buttons call `setEn` / `setDe` from `renderVals()`.

## Scroll-driven story section

- 7 narrative steps rendered as `[data-story-step]` `div`s stacked at full viewport height.
- A sticky panel (`position:sticky; top:0; height:100vh`) holds the crossfading images.
- Negative margin trick (`margin-top:-100vh`) overlays the text steps on the sticky panel without affecting scroll distance.
- `updateStory()` fires on scroll/resize (passive listener), finds the step closest to viewport midpoint, updates `activeStep` and `progress`. Images crossfade via `opacity` transitions driven by the `frames` array.
- Multi-image scenes: `_storyImages(n)` returns multiple paths for scenes 4 and 5; each image becomes its own frame, crossfading within a single narrative step.

## Image extension fallback

`componentDidMount` registers a capturing `error` listener on `document`. If a `story_images/` image fails to load, it tries the other extension (`.png` ↔ `.jpg`). The `data-fb` attribute prevents infinite retry loops.

## Research project cards — optional external link

Each entry in `c.research.projects` may include `href` + `linkLabel`; the card template renders
an `<sc-if value="{{ !!p.href }}">` block with an `↗` link only when `href` is present. Used for
projects with a live external resource (e.g. Project 04 / Theca → Railway demo).

## Publications — async load + genus italicisation

Publications are loaded at mount via `import('./content/publications.js')` and stored in state. `_ital(str)` splits text on known genus names and wraps them in `<i>` React elements. It handles both plain strings and React node outputs.

## Plain-language drawer

`_loadPlain(key, titleNode)` opens the drawer immediately with a `…` placeholder, then fetches `content/plain/<key>.md`. The `.md` files are treated as plain text — paragraphs split on blank lines, genus names italicised. No Markdown parser is used.

## Responsive layout

`_applyResponsive()` is called on resize and directly mutates DOM `style` properties (not state-driven). Breakpoint: `window.innerWidth >= 860` controls the CV grid column layout (`[data-cvgrid]`) and story chapter columns (`[data-storychapter]`).

## No error handling / no loading states for main content

Publications show nothing until the async import resolves (the template renders `[]` initially from `pubData: []`). No spinner or error UI for the publication load failure — only a `console.warn`. Plain-language load errors show an inline message in the drawer.
