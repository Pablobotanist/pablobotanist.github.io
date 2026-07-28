# Architecture

*Last Updated: 2026-07-28*

## Overview

A **static single-page website** with no server, no build pipeline, and no npm dependencies for content. The page is opened directly in a browser (or served by any static file server).

```
Browser
  └─ index.html          ← single entry point
       ├─ <script src="./support.js">       ← dc-runtime (compiled React + framework)
       ├─ <x-dc> ... </x-dc>               ← Mustache-style template body
       └─ <script data-dc-script>           ← Component class (DCLogic subclass)
            ├─ renderVals()                 ← reactive data → template bindings
            ├─ _content()                   ← bilingual (EN/DE) copy
            └─ componentDidMount()
                 ├─ import('./content/publications.js')   ← dynamic ES module load
                 ├─ fetch('content/highlights.md')         ← gallery image + caption data
                 └─ fetch('content/plain/<key>.md')       ← on-demand plain summaries
```

## Data flow

1. **dc-runtime** (`support.js`) boots, finds `<x-dc>`, extracts the template and `<script data-dc-script>`.
2. It instantiates the `Component` class (a `DCLogic` subclass) and calls `renderVals()` to get reactive values.
3. Template `{{ expr }}` interpolations and `<sc-for>`, `<sc-if>` directives are resolved using those values and rendered via React.
4. On mount, publications are loaded asynchronously from `content/publications.js` (ES module import). The story-highlights gallery captions are fetched from `content/highlights.md` and parsed by `_parseHighlights()`. Plain-language summaries are fetched from `content/plain/<key>.md` when the user clicks "Plain language".
5. Clicking a gallery thumbnail opens the image lightbox: a fixed, blurred-backdrop overlay showing the full image and its caption, dismissed by clicking anywhere on it.

## Sections (page order)

| Section | id | Key data source |
|---------|----|----------------|
| Nav | (fixed) | `c.nav` (content object) |
| Hero | `#top` | `c.hero` |
| CV | `#cv` | `c.cv.blocks` |
| Story Highlights | `#highlights` | `content/highlights.md` → `highlights` array (gallery + lightbox) |
| Research (Current Projects) | `#research` | `c.research.projects` |
| Publications | `#publications` | `content/publications.js` → `pubData` |
| Contact | `#contact` | `c.contact` |
| Plain-language drawer | (overlay) | `content/plain/<key>.md` |
| Image lightbox | (overlay) | `content/highlights.md` (via `highlights` array) |

The scroll-driven, multi-scene story section (previously between Hero and Research) was removed; its narrative is now told through the static Story Highlights gallery above.

See [modules.md](modules.md) for details on each file's role.
