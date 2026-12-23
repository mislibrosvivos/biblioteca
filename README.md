# Mis Libros Vivos

Traducciones completas y gratuitas al español de libros clásicos, para familias
que educan en casa. Los libros se leen y se descargan en
**[mislibrosvivos.com](https://mislibrosvivos.com)**.

---

## Maintaining the site

The site is built by `build.py` and published to GitHub Pages by
`.github/workflows/pages.yml` on every push to `main`. The EPUBs are not in
the repo: each edition is a GitHub Release with the EPUB attached.

**Preview locally**

    python -m venv .venv
    .venv\Scripts\pip install -r requirements.txt
    .venv\Scripts\python build.py --serve

Then open http://localhost:8000. The build lists anything still missing.

**Add a book**

1. Create `libros/<slug>/` with `libro.toml` (copy an existing one),
   `descripcion.md`, `padres.md` and `portada.jpg`.
   Give it the next `orden` number: the highest comes first on the home page.
   For an old Spanish text brought up to date, not translated, add
   `tipo = "modernizada"`: the page then says «Edición modernizada».
2. Release it with the translation repo's `free-release` skill
   (`scripts/free_release.py`). It makes the PDF, creates the GitHub release,
   writes these lines in `libro.toml`, and adds the book to archive.org:
   - `release`: the release's tag. `archivo`: the EPUB's file name in it.
   - `pdf`: the PDF's file name. The page then shows «PDF para imprimir».
   - `archive`: the archive.org identifier. The page then links to its reader.
3. Commit and push.

By hand: `gh release create <slug>-v1 <slug>.epub <slug>.pdf --title "<Título>
(edición beta)"`, then fill in the lines above.

A new edition is a new release (`<slug>-v2`). Point `release` at it; the old
one stays downloadable.

**Being found.** The build writes `sitemap.xml` and `robots.txt`, and puts
schema.org `Book` data on each book page.

**Site-wide links** (newsletter, tip jar, feedback form, license) are in
`sitio.toml`.
