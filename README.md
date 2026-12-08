# Notes in Mathematical Analysis

Study notes for Fengyi Yuan's MAT2050 course at CUHK-Shenzhen, Term 1,
2026–2027. [Notes.pdf](Notes.pdf) contains the detailed table of contents
and subject index.

## Topic order

| Part | Topics |
| --- | --- |
| I | Real numbers, order, and completeness |
| II | Sequences, Cauchy criterion, and real powers |
| III | Infinite series, convergence tests, and rearrangements |
| IV | Countability, metric spaces, compactness, and connectedness |
| V | Limits, continuity, extensions, and discontinuities |
| VI | Differentiation on intervals, L’Hôpital’s rule, and Taylor’s theorem |
| VII | Riemann and Riemann–Stieltjes integration |
| VIII | Function sequences, series, Arzelà–Ascoli, and polynomial approximation |
| IX | Multivariable differentiation, contractions, and the inverse function theorem |

The linked contents show parts, sections, subsections, and subsubsections.
The notes include the proof of the Riemann rearrangement theorem.

## Statements and proofs

Results follow the two-sentence form in [Comments042.pdf](Comments042.pdf).
The first sentence introduces the objects and states the hypotheses in
dependency order. The second begins with **Then** and states the conclusion.
Each result states its hypotheses in full. Quantifiers appear before the
predicates they govern. Parallel displayed formulas have separate equation
numbers, with **and** before the final formula.

Each proof immediately follows its statement, outside any statement box.
The **athm** environment sets the label for the following **aproof**, and
**\argument** constructs each inference from its premises and conclusion.
The **\llabel** and **\lref** commands keep proof equation labels local.

    \begin{athm}{prop}{prop:example}[Additive identity]
    Let $x\in\R$.
    Then $x+0=x$.
    \end{athm}
    \begin{aproof}
    \argument{the additive identity axiom}{that $x+0=x$.}
    \end{aproof}

## Build

Run from the repository root with a TeX Live installation.

    latexmk -pdf -interaction=nonstopmode -halt-on-error Notes.tex

For a manual build, run pdfLaTeX, makeindex, and pdfLaTeX twice more.
On Overleaf, select **Notes.tex** as the main document and retain the
directory structure and both style files. Part assembly files are in
**chapters/**, topic sections are in **sections/**, and the document setup
is in **preamble/notes_setup.tex**.
