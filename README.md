# MAT2050 Notes

Study notes for Fengyi Yuan's MAT2050 Lectures 1–13, CUHK-Shenzhen,
Term 1, 2026–2027.

Open [Notes.pdf](Notes.pdf). The PDF provides:

- A table of contents with topic groups, sections, and subsections.
- A lecture-to-section map and original lecture page references.
- A clickable catalogue of definitions, results, and named examples.
- A **Proofs** subsection in every mathematical section. Each result links to
  that subsection; each proof links back to the precise statement.
- A subject index for keyword lookup.

## Template and files

The entry point is **Notes.tex**, retaining the original filename and
the original document class:

    \documentclass[10pt,a4paper]{article}

The original title and author formatting are in **frontmatter/title.tex**.
Both uploaded **.sty** files are preserved without changes.

Notes.tex assembles the document. The six topic groups use the article
class's **\part** command:

| Group | Main topics | Sources |
| --- | --- | --- |
| I | Real numbers and completeness | Lecture 1 |
| II | Sequences, Cauchy criterion, real powers | Lectures 2–4 |
| III | Infinite series | Lectures 5–6 |
| IV | Countability, metric spaces, compactness, connectedness | Lectures 7–10 |
| V | Function limits, continuity, extensions, discontinuities | Lectures 10–12 |
| VI | Differentiation and mean value theorems | Lecture 13 |

Topic assembly files are in **chapters/**; the individual sections are in
**sections/**. The first topic's sections are in **chapters/01_real_numbers.tex**.
Navigation support is in **preamble/notes_setup.tex**.

Proofs follow the [athm, aproof, argument, llabel, and lref
conventions](https://latex.bennokuckuck.de/). The uploaded proof package was
configured for homework. The notes-specific preamble supplies named proof
headings and explicitly restores each target label for deferred proofs;
the uploaded package itself stays unchanged.

To add a result with a deferred proof:

    \begin{athm}{theorem}{thm:new-result}[Descriptive name]
    \proofin{pf:topic}
    The statement, including every hypothesis.
    \end{athm}

    % At the end of the same section:
    \proofs{pf:topic}
    \prooflabel{thm:new-result}\begin{aproof}
    The proof.
    \end{aproof}

## Build

Run from the repository root with a TeX Live installation:

    latexmk -pdf -interaction=nonstopmode -halt-on-error Notes.tex

Without latexmk, run:

    pdflatex -interaction=nonstopmode -halt-on-error Notes.tex
    makeindex Notes.idx
    pdflatex -interaction=nonstopmode -halt-on-error Notes.tex
    pdflatex -interaction=nonstopmode -halt-on-error Notes.tex

Use **Notes.tex** as the main file in Overleaf. Keep the directory structure
and upload both **.sty** files. Compile again if references or the index have
not yet settled.

## Source treatment

The notes reorganize the supplied handouts by mathematical topic, combining
repeated material. Lecture 11 was supplied twice with identical contents
and is treated once. Source page numbers refer to the individual handout.
The main results and proofs from all thirteen lectures are included, and
the key **Think** arguments are completed where indicated. Supplementary
examples and simplifications are identified in the text where appropriate.

The Riemann rearrangement theorem retains the handout's optional,
statement-only status. These are study notes based on the supplied sources,
not an official replacement for the lecture handouts.
