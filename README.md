# Protologic and protological calculus

[![DOI](https://zenodo.org/badge/1477548620.svg)](https://doi.org/10.5281/zenodo.24676911)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Preface

After a thorough critical examination of the currently dominant, dogmatic foundations of mathematics (presented in the series Uncountability of the Continuum), the authors move from analysis to synthesis and construct an entirely new approach to mathematical logic. The present work is deliberately investigative rather than definitive. Instead of offering a finished, self-contained formal system, it traces a continuous line of inquiry, carefully examining the underlying assumptions of classical logic and inviting the reader to follow the same path of reasoning.

This version remains a very early draft. Its premature release was forced by an accidental exposure of the material to AI models through the actions of the authors’ acquaintances.

## Abstract

The paper proposes a fundamentally new approach to the foundations of mathematics - protologic and the corresponding protological calculus. The system is based on the ontology of emptiness (nothingness) and truth, in which negation is stratified into two essentially distinct operators: antagonistic (contrary) and exclusive (contradictory). This makes it possible to explicitly introduce the notion of the referent’s position (internal/syntactic and external/semantic) and to formalize the mechanism of the "contact" of the modalities of being: facts and predictions, or reality and possibility, tracing back to Aristotle. Protologic naturally generates hierarchy, resolves the classical paradoxes of self-reference (the Liar, Russell’s, Curry’s) without revenge, without requiring a type hierarchy or paraconsistency, provides a rigorous mathematical definition of impredicativity and of sophism, and formally justifies the distinctions between cardinal, ordinal and indexical infinities, restoring them to mathematics. Classical, intuitionistic and co-intuitionistic logics, as well as Johansson’s minimal logic, arise inside protologic as special contextual regimes whose instrumental meaning is revealed from a new perspective. Consistency, decidability and completeness of the principal fragments of the system are established. The resulting apparatus makes it possible to axiomatize set theory correctly while preserving compatibility with classical mathematics and eliminating the fundamental methodological errors of the mainstream. This version remains a very early draft. Its premature release was forced by an accidental exposure of the material to AI models through the actions of the authors’ acquaintances. This version remains a very early draft. Its premature release was forced by an accidental exposure of the material to AI models through the actions of the authors’ acquaintances.

## Repository Structure

```text
.
├── article_ru.tex      # Main LaTeX source file in Russian
├── article_ru.bib      # BibTeX bibliography
├── CITATION.cff        # Citation metadata for GitHub and Zenodo
├── LICENSE             # CC BY 4.0 license text
└── README.md           # Project overview and build instructions
```

## Compiling the Paper

To compile the PDF locally using `latexmk` (recommended, handles bibliography passes automatically):

```bash
latexmk -pdf article_ru.tex
```

Alternatively, run `pdflatex` and `bibtex` manually:

```bash
pdflatex article_ru.tex
bibtex article_ru
pdflatex article_ru.tex
pdflatex article_ru.tex
```

## How to Cite

If you reference this work, please cite it via Zenodo or use the following BibTeX entry:

```bibtex
@misc{korotkov2026continuumanother,
  author       = {Korotkov, Roman},
  title        = {Protologic and protological calculus},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v0.3.0},
  doi          = {10.5281/zenodo.24676911},
  url          = {https://doi.org/10.5281/zenodo.24676911}
}
```

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
