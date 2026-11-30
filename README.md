# Shelf Life

Launching the Mute Magazine Archive. A Quarto book accompanying the Slade School of Fine Art exhibition of a full run of Mute magazine (issues 0 to 50), UCL East, One Pool Street.

2026-11-30

Published at: https://mute-publishing.github.io/Shelf-Life/

Event announcement: [Slade School of Fine Art](https://www.ucl.ac.uk/slade/project/slade-art-and-technology-research-lab/shelf-life-launching-the-mute-magazine-archive-20261130-1730/)

Mute archive catalogue: [Corpus Mute](https://corpus.metamute.org/)

## Contents

| File | Description |
| --- | --- |
| `index.qmd` | The exhibition |
| `catalogue.ipynb` | Catalogue of Mute issues, retrieved from the [Corpus Mute](https://corpus.metamute.org/) SPARQL endpoint |
| `biographies.qmd` | Biographies |
| `loe.qmd` | List of exhibits |
| `references.qmd`, `references.bib` | References |
| `_quarto.yml` | Book configuration (HTML, PDF, DOCX, EPUB) |
| `bare-urls-as-href.lua` | Pandoc filter for PDF output |
| `fonts/inter/` | [Inter](https://github.com/rsms/inter) font (Regular, Bold, Italic, Bold Italic) used for PDF output, with its licence |

## Building locally

Requirements: [Quarto](https://quarto.org/), plus a LaTeX distribution with XeLaTeX (e.g. `quarto install tinytex`) for PDF output.

```sh
pip install -r requirements.txt
quarto render
```

Output is written to `_book/`.

## Notebook freeze

`catalogue.ipynb` is frozen (`execute: freeze: true` in `_quarto.yml`), so renders reuse the saved results in `_freeze/` and do not query the SPARQL endpoint. To refresh the catalogue, set `freeze: auto` (or `false`), render, and commit the updated `_freeze/` directory.

## Publishing

A GitHub Actions workflow (`.github/workflows/publish.yml`) renders the book and deploys `_book/` to GitHub Pages on every push to `main`. In the repository settings, set Pages > Source to "GitHub Actions".

## Licence

Code is licensed under the [GNU General Public License v3.0](LICENSE). The book text is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The Inter font in `fonts/inter/` is copyright (c) 2016 The Inter Project Authors and is licensed under the [SIL Open Font License 1.1](fonts/inter/LICENSE.txt). It is not covered by the GPL or CC BY-SA licences above.
