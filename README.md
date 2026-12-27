# An algebraic construction of duality functions for the stochastic U_q(A_n^(1)) vertex model and its degenerations

An accessible version of the paper by Jeffrey Kuan,
[arXiv:1701.04468](https://arxiv.org/abs/1701.04468), published as
Commun. Math. Phys. 359 (2018) 121,
[DOI 10.1007/s00220-018-3108-x](https://doi.org/10.1007/s00220-018-3108-x).

| | |
|---|---|
| Web page | https://jeffrey-kuan.github.io/arxiv-1701.04468/ |
| Tagged PDF | https://jeffrey-kuan.github.io/arxiv-1701.04468/main.pdf |

The text is the arXiv version 2 (31 January 2017). Section, theorem and
equation numbers are the same as in that version.

## What is here

    main.tex      the paper
    main.pdf      the tagged PDF, made by GitHub after each change
    original/     the source package as arXiv serves it, unchanged
    styles/       the package that tags the PDF
    web/          what the web page needs
    .github/      the builds

## What was changed from the arXiv source

- The preamble: the document is tagged (`\DocumentMetadata`), uses the
  Ximera class, and has its title and author in the PDF's metadata.
- The abstract is an `abstract` environment.
- Seven pictures that the arXiv source included as PDF files are drawn
  again from their TikZ code, which the arXiv source kept as comments.
- The text is one column of the class's own width, in a sans-serif font.

The mathematics and the wording are not changed.

## Building

Every commit to `main.tex` is compiled on GitHub with TeX Live 2026, and
the PDF is committed next to it. The web page is built from the same file
and published with GitHub Pages. See `COLLABORATING.md`.
