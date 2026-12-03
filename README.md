# MATLAB Practical File — Mathematics Computer Fundamental

Practical file for the subject **Mathematics Computer Fundamental**,
containing 14 MATLAB experiments (numbers 1–9 and 11–15), the captured
execution outputs, output figures and the complete formatted practical-file
PDF.

> **GitHub repository:** <https://github.com/878785/MATLAB_Practical_File>

---

## Student details

| | |
|---|---|
| **Name** | Sumit Mishra |
| **Roll Number** | 26MCAP101N030 |
| **Institute** | Manav Rachna International Institute of Research & Studies |
| **Subject** | Mathematics Computer Fundamental |
| **Software** | MATLAB |
| **Academic Year** | 2026–2027 |

## Project overview

Every experiment is an independent, self-contained MATLAB script that uses
**only base MATLAB commands** (no toolboxes). Each script starts with
`clc; clear; close all;` and can be run on its own from the MATLAB Editor.
Results are displayed with `disp()` / `fprintf()` and, where applicable,
plotted as figures.

**Verification note:** MATLAB is a licensed product and was not installed in
the environment where this package was prepared. All programs were therefore
executed in **GNU Octave 9.4**, an open-source runtime for MATLAB syntax, and
the outputs/figures included here are the *actual* results of those runs
(labelled as such inside the PDF). Because only base commands are used, the
same scripts run unchanged in MATLAB and produce identical numbers.

**Experiment 10** is not listed in the supplied syllabus (the list jumps from
9 to 11). No program or title was invented for it; the gap is documented in
the PDF and in `Screenshots/`.

## Experiment index

| No. | Experiment | Level (NSQF) | Bloom's level |
|----:|------------|--------------|---------------|
| 1 | Matrix Operations (addition, subtraction, multiplication, transpose) | 1–3 | Apply (L3) |
| 2 | Rank and Inverse of a Matrix (with verification) | 1–3 | Apply (L3) |
| 3 | Linear Equations: Gaussian Elimination and Inverse Method | 1–3 | Apply (L3) |
| 4 | Eigenvalues and Eigenvectors | 1–3 | Apply (L3) |
| 5 | Verification of the Cayley–Hamilton Theorem | 1–3 | Apply (L3) |
| 6 | Singular Value Decomposition (SVD) | 1–3 | Apply (L3) |
| 7 | Descriptive Statistics (mean, median, mode, range, variance, std) | 1–3 | Apply (L3) |
| 8 | Binomial, Poisson and Normal Distributions (comparison) | 4–6 | Analyze (L4) |
| 9 | Hypothesis Testing — one-sample t-test | 4–6 | Apply (L3) |
| 10 | *not listed in the syllabus — deliberately omitted* | — | — |
| 11 | Linear Programming Problem — Graphical Method | 4–6 | Analyze (L4) |
| 12 | Linear Programming Problem — Simplex Method | 4–6 | Apply (L3) |
| 13 | Transportation Problem (North-West Corner Rule + MODI test) | 7–10 | Analyze (L4) |
| 14 | PERT Network (expected times, critical path, completion probability) | 7–10 | Create (L6) |
| 15 | CPM Network (critical path and project duration) | 7–10 | Create (L6) |

## Software requirements

* MATLAB (any recent release; base functions only — **no toolbox needed**),
  or GNU Octave 4.4+ for a free alternative.
* No additional files, datasets or add-ons are required.

## How to run each program

1. Open MATLAB and set the current folder to `MATLAB_Programs/`.
2. Open the required file, e.g. `Experiment_01_Matrix_Operations.m`, in the
   Editor.
3. Press **Run**. The command window prints the results; figures (where the
   experiment has plots) open in a Figure window.
4. To reproduce the output images of this package in MATLAB: after running,
   capture the Editor and Command Window (see Appendix B of the PDF).

## Folder structure

```
MATLAB_Practical_File/
|-- MATLAB_Programs/          14 independent .m scripts
|-- Screenshots/              Experiment_01/ ... Experiment_15/
|   |                         Code_Listing.png   (verbatim source listing)
|   |                         Command_Output.png (actual execution output)
|   |                         Execution_Output.txt (same output as text)
|   |                         Figure_01.png      (plots, where applicable)
|-- Documentation/            Sumit_Mishra_MATLAB_Practical_File.pdf
`-- README.md                 this file
```

## Repository

<https://github.com/878785/MATLAB_Practical_File>

The repository currently contains only a stub `README.md`; this project can be
published with:

```bash
git clone https://github.com/878785/MATLAB_Practical_File.git
cd MATLAB_Practical_File
# copy MATLAB_Programs/, Screenshots/, Documentation/ and README.md into it
git add .
git commit -m "Add MATLAB practical file: programs, screenshots, PDF"
git push origin main
```