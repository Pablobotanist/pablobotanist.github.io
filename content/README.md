# How to update this website's content

You can change everything below **without editing the code**. Just edit these
files (or drop in new images with the same file names) and reload the page.

## 1. Images — folder `story_images/`

Replace any file with your own photo, keeping the **same file name**:

| File                     | Where it shows            | Suggested size (landscape) |
|--------------------------|---------------------------|----------------------------|
| `hero.jpg`               | Big top banner            | ~2000 × 1150 px            |
| `portrait.jpg`           | CV portrait               | ~640 × 800 px (upright)    |
| `story_001.jpg` … `_007` | The 7 scroll-story scenes | ~1600 × 1000 px            |

Story scenes, in order:
1. Permian landscape / volcanic scene
2. Surviving forest / living plants
3. Dead Sea outcrop / Jordan field site
4. Mummified leaf on rock
5. *Dicroidium* fossil frond
6. Cuticle under microscope
7. Recovering landscape

Either **`.png` or `.jpg`** works — just keep the name (e.g. `story_003.png`
or `story_003.jpg`). If both exist for the same slot, `.png` is used first for
story scenes. Story scenes 1–6 are currently PNGs; scene 7 and the hero/portrait
are placeholders you can replace with either format.

**Two (or more) images in one scene:** scenes 4 and 5 show two stacked images —
`story_004a` + `story_004b`, and `story_005a` + `story_005b`. To change which
scenes are multi-image, edit the `_storyImages` list near the top of the
`renderVals` section in the main page file (it's commented), or just ask.

## 2. Publications — file `content/publications.js`

Every publication is one line in that file. Copy a line to add a paper, delete a
line to remove one. Full instructions are written at the top of the file.

## 3. Plain-language summaries — folder `content/plain/`

Each summary is a plain text file, e.g. `hidden_cradle.md`. Just write normal
text; separate paragraphs with a blank line. Genus names (Dicroidium,
Rhabdotaenia, etc.) are italicised automatically.

To give another paper a "Plain language" button: create a new text file here
(e.g. `content/plain/my_paper.md`) and add `plain: 'my_paper'` to that paper's
line in `publications.js`.

## 4. Downloadable CV

Put your CV PDF in the project root named exactly `Patrick-Blomenkemper-CV.pdf`
and the "Download full CV" button will serve it.
