# Modules

*Last Updated: 2026-07-28*

## `support.js` — dc-runtime

Pre-compiled bundle; do not edit. Provides:
- `DCLogic` base class (React component lifecycle: `componentDidMount`, `componentWillUnmount`, `setState`, `renderVals`)
- Template engine: `{{ expr }}`, `<sc-for>`, `<sc-if>`, `<sc-placeholder>` (streaming shimmer)
- Parse utilities: `parseDcDocument`, `parseDcText`, `parseDataProps`
- React (`h`, `getReact`, `getReactDOM`) — expects `window.React` / `window.ReactDOM` to be present; dc-runtime loads them itself

To rebuild `support.js` from source: `cd dc-runtime && bun run build` (dc-runtime source not present in this folder).

---

## `image-slot.js` — `<image-slot>` web component

A drag-and-drop image placeholder component from the omelette design scaffold. Not wired into the current HTML markup. Attributes: `id`, `shape`, `radius`, `fit`, `src`, `credit`, `credit-href`, `placeholder`. Persists drops via a `.image-slots.state.json` sidecar (sibling to the HTML file).

---

## `content/publications.js` — Publication data

ES module, loaded at runtime via `import()`. Exports:

| Export | Type | Description |
|--------|------|-------------|
| `publications` | `Array<PubEntry>` | Peer-reviewed papers, newest first |
| `outreach` | `Array<PubEntry>` | Science communication items |

**`PubEntry` fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `year` | yes | String, e.g. `'2025'` (or `'In press'`) |
| `title` | yes | Full title (genus names auto-italicised by `_ital()`) |
| `authors` | yes | Author list string |
| `venue` | yes | Journal + volume |
| `href` | no | DOI or URL — omit for in-press entries with no DOI yet; the button is hidden via `<sc-if value="{{ !!p.href }}">` when absent |
| `link` | no | Button label, e.g. `'DOI'` — only rendered when `href` is set |
| `plain` | no | Filename stem in `content/plain/` — enables the "Plain language" drawer button |

---

## `content/plain/*.md` — Plain-language summaries

Plain text files fetched on demand. Format: paragraphs separated by blank lines. Genus names (`Dicroidium`, `Rhabdotaenia`, `Saportaea`, `Cryptokerpia sarlaccophora`, `Dicroidium bandelii`, `Saportaea salisburioides`) are auto-italicised by `_ital()` when displayed.

Current files:
- `hidden_cradle.md` — Science 2018
- `dicroidium_whole_plant.md` — RevPalPalyn 2020
- `bennettitalean_leaves.md` — Frontiers 2021
- `garden_of_delights.md` — JoPalaeoSci 2021
- `2026_coalballs.md` — Geological Curator (in press)

---

## `content/highlights.md` — Story-highlights gallery data

Fetched once at mount (`fetch('content/highlights.md')`), parsed by `_parseHighlights()` into
`state.highlights`. Format: blocks introduced by `### <filename>` (a file in `story_images/`),
followed by a caption paragraph shown in the lightbox when that image is clicked. Order in the
file = order shown in the gallery. Swapping a picture only requires replacing the file in
`story_images/` with the same name — no code or content-file changes needed.

---

## Inline component (`<script data-dc-script>` in `.dc.html`)

The `Component extends DCLogic` class defined at the bottom of the HTML file. Key methods:

| Method | Purpose |
|--------|---------|
| `renderVals()` | Returns all template bindings; called on every state change |
| `_content()` | Returns bilingual (EN/DE) copy object |
| `_parseHighlights(txt)` | Parses `content/highlights.md` into `[{ img, caption }, ...]` |
| `_ital(str)` | Italicises genus names; returns a string or a React element |
| `_loadPlain(key, titleNode)` | Fetches and displays a plain-language summary in the drawer |
| `_applyResponsive()` | Adjusts the CV grid layout on resize (breakpoint: 860 px) |

State shape: `{ lang, plainOpen, plainTitleNode, plainParas, pubData, outreachData, highlights, lightboxOpen, lightboxSrc, lightboxCaption }`
