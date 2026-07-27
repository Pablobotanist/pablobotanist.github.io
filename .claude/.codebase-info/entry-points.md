# Entry Points

*Last Updated: 2026-07-10*

## Browser entry point

**`index.html`** — open this file in a browser or serve the project root with any static server.

> The filename contains a space, so quote it or percent-encode when using CLI tools:
> `open "index.html"` or `python3 -m http.server 8000`

## Runtime boot sequence

1. `<script src="./support.js">` — loads dc-runtime synchronously; registers `DCLogic`, custom elements, and the React render loop.
2. dc-runtime scans the document for `<x-dc>` and `<script data-dc-script>`, extracts the template and the component source, and instantiates `Component extends DCLogic`.
3. `Component.componentDidMount()` fires:
   - Attaches scroll/resize listeners for the story section.
   - `import('./content/publications.js')` — asynchronous; populates publications once resolved.
   - Registers an `error` listener on `document` for image extension fallback.
4. `renderVals()` is called on every state update and returns the full data object that drives template re-renders.

## Dynamic data loads (secondary entry points)

| Trigger | File fetched | When |
|---------|-------------|------|
| Mount | `content/publications.js` | Immediately on page load (async ES import) |
| User clicks "Plain language" | `content/plain/<key>.md` | On demand; key comes from `publications.js` entry |
