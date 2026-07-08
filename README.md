# UoE-PhD-Thesis-Latex-Template

A LaTeX template for writing a PhD thesis at the University of Edinburgh, based
on the official `infthesis` document class from the School of Informatics.

## Requirements

- A LaTeX distribution such as TeX Live, MacTeX, or MiKTeX
- BibTeX for bibliography processing
- The packages loaded in `main.tex` (most ship with a full TeX Live install)

## Building

Open `main.tex` in your LaTeX editor (VS Code with LaTeX Workshop, Overleaf,
TeXstudio, etc.) and build it. The editor compiles all chapters and the
bibliography together and produces `main.pdf`.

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

Add references to `mythesis.bib`.
