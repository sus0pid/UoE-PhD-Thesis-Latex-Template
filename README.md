# UoE-PhD-Thesis-Latex-Template

A LaTeX template for writing a PhD thesis at the University of Edinburgh, based
on the official `infthesis` document class from the School of Informatics.

## Requirements

- A LaTeX distribution such as TeX Live, MacTeX, or MiKTeX
- BibTeX for bibliography processing
- The packages loaded in `main.tex` (most ship with a full TeX Live install)

## Building

Compile the thesis with the standard LaTeX + BibTeX sequence:

```sh
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

This produces `main.pdf`. Running `pdflatex` twice after `bibtex` resolves all
cross-references and citations.

If you prefer, `latexmk -pdf main.tex` runs the full sequence automatically.

## Project structure

```
main.tex            Top-level document: class options, packages, macros, front matter
infthesis.cls       University of Edinburgh Informatics thesis class
eushield.sty        University crest package used on the title page
eushield-normal.pdf University crest image
eushield.eps        University crest image (EPS)
mythesis.bib        Bibliography database
chapters/           Individual chapter source files
```

The chapter files are included from `main.tex` via `\include`:

- `chapters/introduction.tex`
- `chapters/background.tex`
- `chapters/part1.tex`
- `chapters/part2.tex`
- `chapters/part3.tex`
- `chapters/conclusion.tex`

## Customising

Edit the following in `main.tex` to set up your thesis:

- `\documentclass[phd,icsa,twoside,logo]{infthesis}`: degree type and research
  institute. See the comments at the top of `main.tex` for the full list of
  options.
- `\title{...}`: your thesis title
- `\author{...}`: your name
- `\submityear{...}`: year of submission
- `\abstract{...}`: your abstract
- The `laysummary`, `acknowledgements`, and `declaration` blocks in the
  document body

Add figures under the directories listed in the `\graphicspath` block, and add
references to `mythesis.bib`.
