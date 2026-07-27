# Onboarding

*Last Updated: 2026-07-10*

## Run locally

The site is a static file — no build step needed.

```bash
# Option A: Python (built into macOS)
cd /Users/patrick/Desktop/personal_website
python3 -m http.server 8000
# Open http://localhost:8000/index.html

# Option B: open directly in browser (some features like ES module imports need a server)
open "index.html"
```

> ES module imports (`content/publications.js`) require an HTTP server — direct `file://` opens may block them in some browsers. Use the Python server if publications don't appear.

## Common content tasks

All content changes happen in three places — **no code edits needed**:

| Task | File to edit |
|------|-------------|
| Add / remove a publication | `content/publications.js` — copy/delete a `{ ... }` block |
| Add a plain-language summary | Create `content/plain/<stem>.md`; add `plain: '<stem>'` to the pub entry |
| Replace a story image | Drop a file in `story_images/` with the exact same name (`story_003.png`, etc.) |
| Replace the hero or portrait | `story_images/hero.jpg` or `story_images/portrait.jpg` |
| Add the CV PDF | Place `Patrick-Blomenkemper-CV.pdf` in the project root |
| Edit bio, CV text, or section copy | Edit the `_content()` method in `index.html` |
| Edit scroll-story narrative | Edit the `_steps()` method in `index.html` |

Full image conventions are in `content/README.md`.

## Rebuild `support.js` (only if changing dc-runtime itself)

```bash
cd dc-runtime   # dc-runtime source is not in this folder — locate it separately
bun run build
# copy the output back to support.js in the project root
```

This is rarely needed — content and layout changes never require it.

## Switch language

The site supports English and German. Language is toggled via buttons in the nav (EN / DE) and persisted in `localStorage`. To add/edit copy: edit `_content()` and `_steps()` in `index.html`, both `en` and `de` keys.
