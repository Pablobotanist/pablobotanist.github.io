# Architecture

*Last Updated: 2026-07-10*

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
            ├─ _steps()                     ← scroll-story narrative steps
            └─ componentDidMount()
                 ├─ import('./content/publications.js')   ← dynamic ES module load
                 └─ fetch('content/plain/<key>.md')       ← on-demand plain summaries
```

## Data flow

1. **dc-runtime** (`support.js`) boots, finds `<x-dc>`, extracts the template and `<script data-dc-script>`.
2. It instantiates the `Component` class (a `DCLogic` subclass) and calls `renderVals()` to get reactive values.
3. Template `{{ expr }}` interpolations and `<sc-for>`, `<sc-if>` directives are resolved using those values and rendered via React.
4. On mount, publications are loaded asynchronously from `content/publications.js` (ES module import). Plain-language summaries are fetched from `content/plain/<key>.md` when the user clicks "Plain language".
5. Scroll events drive the story section: `updateStory()` watches `[data-story-step]` elements and updates `activeStep` / `progress` state, crossfading images in the sticky panel.

## Sections (page order)

| Section | id | Key data source |
|---------|----|----------------|
| Nav | (fixed) | `c.nav` (content object) |
| Hero | `#top` | `c.hero` |
| Story | `#story` | `_steps()` → `frames` array |
| Research | `#research` | `c.research.projects` |
| CV | `#cv` | `c.cv.blocks` |
| Publications | `#publications` | `content/publications.js` → `pubData` |
| Contact | `#contact` | `c.contact` |
| Plain-language drawer | (overlay) | `content/plain/<key>.md` |

See [modules.md](modules.md) for details on each file's role.
