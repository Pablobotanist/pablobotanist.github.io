# Patrick Blomenkemper — Personal Website: Codebase Map

*Last Updated: 2026-07-10*

Single-page academic website for a palaeobotanist. One `.dc.html` file powered by the **dc-runtime** React-based templating framework. No build step for content edits — open the HTML file directly (or serve it) and edit the content files.

## Documents

| Doc | What it covers |
|-----|---------------|
| [architecture.md](architecture.md) | How dc-runtime renders the page; component/data flow |
| [tech-landscape.md](tech-landscape.md) | Stack: dc-runtime, React, Google Fonts, no bundler |
| [directory-structure.md](directory-structure.md) | Annotated file tree |
| [entry-points.md](entry-points.md) | Where execution begins; what to open in a browser |
| [modules.md](modules.md) | support.js, image-slot.js, publications.js, plain/*.md |
| [patterns.md](patterns.md) | Templating, i18n, scroll-driven story, image fallback |
| [coding-style.md](coding-style.md) | Conventions in the dc script and content files |
| [onboarding.md](onboarding.md) | How to run it; how to update content |

## How to use / maintain this map

- The hook re-injects `INDEX.md` on every prompt — read the linked docs on demand.
- After adding or renaming files, run `/codebase-mapper:update-codebase-map` to refresh.
- Never edit `CLAUDE.md` — the hook handles loading automatically.
