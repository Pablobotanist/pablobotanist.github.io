# Coding Style

*Last Updated: 2026-07-10*

No linter or formatter config files are present. Conventions are derived from the existing code.

## HTML / template (`index.html`)

- All CSS is **inline styles** — no external stylesheet, no CSS classes (except dc-runtime internals like `.sc-placeholder`).
- Style values use `clamp()` for fluid typography: `font-size:clamp(44px,7.5vw,104px)`.
- Color palette is warm/earthy: background `#f0e9db`, text `#2b241c`, accent gold `#c9a45c`, forest green `#3f5d3a`.
- Spacing in multiples of 2px; padding values typically 14–40px for components, 110px for section vertical padding.
- Sections have `id` anchors matching nav hrefs: `#top`, `#story`, `#research`, `#cv`, `#publications`, `#contact`.
- Data attributes used for JS hooks: `data-story-step`, `data-story-section`, `data-cvgrid`, `data-storychapter`, `data-navlinks`.

## Component logic (`<script data-dc-script>`)

- `class Component extends DCLogic` — single class, all logic inline.
- Methods prefixed with `_` are private helpers (`_content`, `_steps`, `_ital`, `_loadPlain`, `_storyImages`, `_applyResponsive`).
- Arrow functions used for event handler class fields (`_applyResponsive = () => { ... }`).
- `renderVals()` is the sole reactive output method — returns a flat object of template bindings.
- State updates via `this.setState({ key: value })` (dc-runtime equivalent of React `setState`).
- No external dependencies imported in the component; React accessed via `window.React` inside `_ital()`.

## `content/publications.js`

- Plain ES module with two named exports: `publications` and `outreach`.
- Each entry is a single-line object literal `{ year, title, authors, venue, href, link [, plain] }`.
- Unicode escapes used for special characters (e.g. `—` for em-dash, `’` for right quote).
- Comment block at the top explains every field — intended to be edited by a non-developer.

## `content/plain/*.md`

- Plain prose, no Markdown syntax (headings, bold, etc. are ignored — only blank-line paragraph splitting is used).
- Genus names are italicised programmatically; no need to write `*Dicroidium*` in the files.
