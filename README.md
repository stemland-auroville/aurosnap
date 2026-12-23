# Auro-Snap-

Math modules in Snap! to visualise and build projects.

This repository holds the source of the **Auro Snap** book, written with [Quarto](https://quarto.org/docs/books).

## Install

1. Install Git.
2. Install Quarto from <https://quarto.org/docs/get-started/>. On macOS with Homebrew you can use:

   ```bash
   brew install --cask quarto
   ```

3. Get the book:

   ```bash
   git clone https://github.com/STEMland-Auroville/Auro-Snap.git
   cd Auro-Snap-
   ```

4. Only for PDF output, install TinyTeX:

   ```bash
   quarto install tinytex
   ```

Check the setup with `quarto check`.

## Run

Run these from the book folder.

Preview in the browser, reloading as you edit (press `Ctrl+C` to stop):

```bash
quarto preview
```

Build the web version into `_book/`:

```bash
quarto render --to html
```

Build the PDF (needs TinyTeX or another TeX installation):

```bash
quarto render --to pdf
```

`quarto render` with no `--to` builds both.

## Files

| File | Purpose |
|---|---|
| `_quarto.yml` | Title, author, date, parts, chapter order and output formats |
| `index.qmd` | Introduction, the book's home page. An HTML book must have this file |
| `dienes.qmd`, `number-grid.qmd`, `integers.qmd`, `patterns.qmd`, `factors.qmd`, `write-math.qmd` | Numbers and patterns |
| `fractions.qmd`, `fraction-library.qmd` | Fractions |
| `circles.qmd`, `triangles.qmd`, `angles.qmd` | Geometry |
| `sensing.qmd` | Tools |
| `version-history.qmd` | Appendix: changes between library versions |
| `images/` | Pictures used by the chapters |
| `_book/` | Built output, not committed |

## Add or edit a chapter

1. Create a `.qmd` file, for example `fractions.qmd`, starting with one `#` heading for the chapter title.
2. Add it under `chapters:` in `_quarto.yml`, in the order you want it to appear.
3. Run `quarto preview` to check it.

To cite a source, add its entry to `references.bib`, add `bibliography: references.bib` to `_quarto.yml`, list `references.qmd` as a chapter, and write `@key` in the text.

## Convert a Word document

1. Copy the `.docx` file into the book folder (next to `_quarto.yml`, not inside `_book/`, which Quarto deletes and rebuilds).
2. Convert it, replacing `mydoc` with your file name:

   ```bash
   quarto pandoc mydoc.docx -t markdown --extract-media=images -o mydoc.qmd
   ```

   Pictures are saved in `images/media/`.

3. Tidy up `mydoc.qmd`: check headings, tables, equations and picture sizes.
4. Add it under `chapters:` in `_quarto.yml`.

Notes:

- If you convert several documents, give each its own picture folder, such as `--extract-media=images/mydoc`, so pictures with the same name do not overwrite each other.
- Converting again overwrites `mydoc.qmd`, so make later changes in the `.qmd` file.
- Commit the `.qmd` file and its pictures together.

## Save your changes

```bash
git add .
git commit -m "Describe your change"
git push origin main
```

`git add .` adds every new file, including any Word documents in the folder. This repository is public, so keep out anything you do not want to share.

## Publish on GitHub Pages

You need write access to the repository.

```bash
quarto render --to html
quarto publish gh-pages --no-render
```

The first run asks you to confirm and creates the `gh-pages` branch. The book is then served at <https://stemland-auroville.github.io/Auro-Snap/>.

- If you see a 404, wait a few minutes. Then check **Settings → Pages** on GitHub: the source should be the `gh-pages` branch, root folder.
- To update the site, run the two commands again. Pushing to `main` alone does not update it.
