# MAT2050 Notes

Study notes for Fengyi Yuan's MAT2050 Lectures 1–25, CUHK-Shenzhen,
Term 1, 2026–2027. Open [Notes.pdf](Notes.pdf) for the linked table of
contents, subject index, and catalogue of definitions and results.

## Topic order

| Part | Topics | Lecture sources |
| --- | --- | --- |
| I | Real numbers, order, and completeness | 1 |
| II | Sequences, Cauchy criterion, and real powers | 2–4 |
| III | Infinite series, convergence tests, and rearrangements | 5–6 |
| IV | Countability, metric spaces, compactness, and connectedness | 7–10 |
| V | Limits, continuity, extensions, and discontinuities | 10–12 |
| VI | Differentiation on intervals, L’Hôpital’s rule, and Taylor’s theorem | 13–15 |
| VII | Riemann and Riemann–Stieltjes integration | 15–19 |
| VIII | Function sequences, series, Arzelà–Ascoli, and polynomial approximation | 19–23 |
| IX | Multivariable differentiation, contractions, and the inverse function theorem | 23–25 |

The linked contents show parts, sections, subsections, and subsubsections.
Repeated results from the handouts are incorporated once, including the two
identical copies of Lecture 11. The source lines use the individual lecture
PDFs’ page numbers. The notes include the proof of the optional Riemann
rearrangement theorem.

## Statements and proofs

Results follow the two-sentence form in [Comments042.pdf](Comments042.pdf).
The first sentence introduces the objects and states the hypotheses in
dependency order. The second begins with **Then** and states the conclusion.
Quantifiers appear before the predicates they govern.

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
