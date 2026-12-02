# BasketSuperHints — ICML paper

ICML 2026 submission draft for BasketSuperHints (v2, accepted at ~73% novelty,
2026-11-28).

## Contents

- `main.tex` — the paper (intro + method; evaluation is a pre-registered
  design, no empirical results yet — the author will verify the eval data)
- `main.pdf` — compiled PDF (5 pages)
- `references.bib` — bibliography
- `icml2026.sty`, `icml2026.bst`, `algorithm.sty`, `algorithmic.sty`,
  `fancyhdr.sty` — official ICML 2026 style files
- `forloop.sty` — minimal local reimplementation of the forloop loop macro
  required by `icml2026.sty` (the full TeX collection was not installed)

## Compile

```sh
cd paper
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Status

Methods paper. No results are reported in this version: the data audit and
pilot that would confirm or kill the claim are specified with kill thresholds
in Section 4, pending the author's verification of the underlying data.
