# Directory Structure

*Last Updated: 2026-08-02*

```
personal_website/
├── index.html   ← THE page: template + component logic + all copy; static <head> holds SEO/OG/JSON-LD
├── support.js                     ← dc-runtime compiled bundle (do not edit)
├── image-slot.js                  ← image-placeholder web component (design scaffold)
├── robots.txt                     ← crawler directives; points to sitemap
├── sitemap.xml                    ← single-URL sitemap for search engines
├── Patrick-Blomenkemper-CV.pdf    ← linked by the CV download button
├── Patrick-Blomenkemper-CV.docx   ← editable CV source
│
├── content/
│   ├── publications.js            ← ES module: peer-reviewed pubs + outreach entries
│   ├── README.md                  ← content-editor guide (images, pubs, plain summaries, CV)
│   └── plain/
│       ├── hidden_cradle.md       ← plain-language summary for Science 2018 paper
│       ├── dicroidium_whole_plant.md
│       ├── bennettitalean_leaves.md
│       └── garden_of_delights.md
│
└── story_images/
    ├── hero.jpg                   ← full-bleed hero banner
    ├── portrait.jpg               ← CV portrait (placeholder — replace with real photo)
    ├── story_001.png … story_007  ← scroll-story scenes (PNG preferred, .jpg fallback)
    ├── story_004a.png, story_004b.png  ← scene 4 has two stacked images
    └── story_005a.png, story_005b.png  ← scene 5 has two stacked images
```

## Notes

- `story_images/` naming convention: `story_00N.png` (single) or `story_00Na.png` + `story_00Nb.png` (multi). The `_storyImages()` method in the component controls which scenes are multi-image.
- Image fallback: if `.png` is missing, `support.js` tries `.jpg` (and vice-versa).
- The CV PDF (`Patrick-Blomenkemper-CV.pdf`) is linked by the "Download full CV" button; `.docx` is the editable source.
- `robots.txt` / `sitemap.xml` are served at the site root by GitHub Pages (`https://pablobotanist.github.io/`). Update the `<loc>`/`Sitemap:` URLs if the domain changes.
- No `node_modules/`, no lockfiles, no build artifacts checked in.
