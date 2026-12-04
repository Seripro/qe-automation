---
marp: true
theme: default
size: 16:9
paginate: true
lang: en
title: "SeeK-path: Choosing a path for a band diagram"
description: "A paper presentation on Hinuma et al., Computational Materials Science 128 (2017), 140–184."
style: |
  section {
    background: white;
    color: black;
    font-family: Arial, Helvetica, sans-serif;
    font-size: 38px;
    line-height: 1.35;
    padding: 54px 72px 64px;
  }
  h1 { color: black; font-size: 62px; line-height: 1.15; }
  h2 { color: black; font-size: 48px; line-height: 1.15; margin-bottom: 32px; }
  p, li { margin-top: 16px; margin-bottom: 16px; }
  strong { color: black; }
  a { color: black; }
  code { color: black; background: none; }
  footer { color: black; font-size: 20px; bottom: 24px; left: 72px; }
  section::after { color: black; font-size: 20px; bottom: 24px; right: 36px; }
  section.cover { justify-content: center; }
  section.cover h1 { margin-bottom: 24px; }
  section.cover p { font-size: 38px; }
  section.figure { justify-content: flex-start; }
  section.figure h2 { margin-bottom: 12px; }
  section.figure p { text-align: center; margin: 10px 0; }
  section.figure img { object-fit: contain; max-width: 100%; }
  section.figure > p:last-of-type { font-size: 34px; }
  section.figure.side-by-side {
    display: grid;
    grid-template-columns: 510px 1fr;
    grid-template-rows: 84px 490px;
    column-gap: 48px;
    align-content: start;
    align-items: center;
  }
  section.figure.side-by-side h2 { grid-column: 1 / -1; }
  section.figure.side-by-side > p:last-of-type { font-size: 38px; text-align: left; }
  section.reference p { font-size: 34px; }
---

<!-- _class: cover -->
<!-- _paginate: false -->

# SeeK-path

Choosing a path for a band diagram

Hinuma et al. (2017)

<!--
Today, I will introduce the paper behind SeeK-path.
This tool chooses a path for a band diagram.
I use it in my Quantum ESPRESSO web app.

Source: Hinuma et al., Band structure diagram paths based on crystallography,
Computational Materials Science 128 (2017), 140–184.
DOI: https://doi.org/10.1016/j.commatsci.2016.10.015
-->

---

<!-- _footer: "My project" -->

## Why I chose this paper

My app runs **Quantum ESPRESSO (QE)**.

It uses **SeeK-path** to choose band paths.

I want to understand how this choice works.

<!--
My project helps users run QE in a web browser.
The app already uses SeeK-path.
This paper helps me understand the reason for the paths it gives.

Source: ../../scripts/generate_kpath.py and ../gui-workflow-spec.md.
This slide describes my project, not a result of the paper.
-->

---

<!-- _class: figure -->
<!-- _footer: "My Si calculation, 19 Nov 2026" -->

## A band diagram

![h:420](seekpath-slides-assets/silicon-bands.png)

Vertical: energy. Horizontal: distance along a k path.

<!--
This is a silicon band diagram from my project.
Each curve shows the energy of one band.
The horizontal axis follows a path through k space.
The symbols at the bottom name points on that path.
The vertical axis uses the Fermi energy as zero.
I use this figure to explain the axes, not to claim that all calculation settings are fully checked.

Source: ../experiments/silicon/2026-11-19-band.md and its output/bands.png.
The image is a grayscale copy of the original plot.
-->

---

<!-- _footer: "Paper: Sec. 1, pp. 140–141" -->

## The path problem

k space is **three-dimensional**.

A band diagram follows **a few lines**.

Which lines should we choose?

<!--
We cannot show all of three-dimensional k space in one usual band diagram.
We choose a set of lines and plot the energies along them.
A good common rule is useful when we study many materials.

Source: Paper, Section 1, pp. 140–141, PDF pages 1–2.
-->

---

<!-- _footer: "Paper: Sec. 1, p. 141" -->

## Earlier work

Setyawan and Curtarolo (2010)

- Gave standard cells and band paths.
- Made automatic path choice possible.

This paper builds on their work.

<!--
An automatic path was already possible before this paper.
Setyawan and Curtarolo gave a set of cells, point names, and paths.
Hinuma and coauthors discuss problems with the cell rules, point names, and use of crystal symmetry.

Source: Paper, Section 1, p. 141, PDF page 2.
Earlier work: W. Setyawan and S. Curtarolo, Computational Materials Science
49 (2010), 299–312, reference 3 in the paper.
-->

---

<!-- _footer: "Paper: Sec. 1, p. 141" -->

## What this paper adds

- Common rules for crystal cells.
- Standard names for k points.
- Paths based on crystal symmetry.

<!--
The paper brings the cell rules and point names into line with crystallographic conventions.
These are common rules used to describe crystals.
It also uses the symmetry of the full crystal to decide which lines to include.
The point names follow CDML and the Bilbao Crystallographic Server where names already exist.

Source: Paper, Section 1, p. 141, PDF page 2.
The paper also defines extra labels that do not conflict with those conventions.
-->

---

<!-- _footer: "Paper: Secs. 2–4" -->

## How the method works

1. Use one standard cell for the k coordinates.
2. Find special k points and lines.
3. Choose the path for the crystal symmetry.

<!--
First, the method uses a clear cell definition.
This matters because k coordinates depend on the basis vectors.
Next, it groups points and lines by symmetry.
Then, it chooses the lines needed for a useful band overview.

Source: Paper, Sections 2–4.
The detailed method uses Wyckoff-position ideas in reciprocal space,
basis transformations, and tables of point coordinates and paths.
-->

---

<!-- _footer: "Paper: Sec. 4.3, Rules 1–4, p. 153" -->

## The path uses crystal symmetry

Include special points and lines.

Add lines when the crystal needs them.

**The lattice type alone is not enough.**

<!--
Special points and lines have symmetry that general points do not have.
The authors give four rules for the paths.
These rules cover the special points and lines and add some connecting lines.
The full crystal symmetry can require extra lines, even for the same lattice type.

Source: Paper, Section 4.3, Rules 1–4 on p. 153, PDF page 14.
Rules 1–3 start with the highest symmetry for the Bravais lattice.
Rule 4 also includes special points and lines of the actual crystal.
Sections 4.4–4.5 discuss cases beyond the initial time-reversal assumption.
If both time-reversal and inversion symmetry are absent, the method adds the inverted path.
-->

---

<!-- _class: figure side-by-side -->
<!-- _footer: "Paper: Fig. 2, p. 175. Cropped, grayscale." -->

## An extra line in a cubic lattice

![h:490](seekpath-slides-assets/paper-fig-02.png)

Some crystals also need  
**M–X₁**.

<!--
This is the first Brillouin zone for a simple cubic lattice.
Gamma is at the center.
The paper gives a base path and an extra line, M to X one.
Some space groups need this extra line.
The next slide shows why.

Source: Paper, Figure 2, p. 175, PDF page 36, and Section 4.3.1.
The figure is cropped from the original page and changed to grayscale.
The dashed line is the additional segment M–X₁.
-->

---

<!-- _class: figure side-by-side -->
<!-- _footer: "Paper: Sec. 4.3.1, Fig. 26, p. 181. Cropped, grayscale." -->

## Two paths can give different bands

![h:490](seekpath-slides-assets/paper-fig-26.png)

Compare **X–M** and **X₁–M**.  
**Cr₃Si:** same bands.  
**AlPt:** different bands.

<!--
Both materials have a simple cubic Bravais lattice.
For each material, compare the two sides of M.
For chromium three silicon, the two paths give the same bands.
For aluminium platinum, the bands differ.
So aluminium platinum needs the extra line.
We compare the two paths within each material, not the energies of the two materials.

Source: Paper, Section 4.3.1, pp. 159–160, and Figure 26, p. 181, PDF page 42.
The paper uses PBE, PAW, and VASP for this calculation.
The figure is cropped and changed to grayscale. No band data were changed.
-->

---

<!-- _footer: "Paper: Sec. 5, pp. 164–165" -->

## SeeK-path as a tool

**Input**
Cell vectors, atom positions, and atom types.

**Output**
A standard primitive cell, k points, and a path.

<!--
SeeK-path takes a crystal structure as input.
It uses spglib to find crystal symmetry.
It then uses the paper's tables and formulas to return points and a path.
It also returns the primitive cell used to define the coordinates.
The user can state whether time-reversal symmetry is present.

Source: Paper, Section 5, especially pp. 164–166.
The input format is (cell, positions, numbers).
Point positions use the returned primitive reciprocal basis.
SeeK-path chooses the path. It does not calculate the band energies.
-->

---

<!-- _class: figure side-by-side -->
<!-- _footer: "Paper: Fig. 3, p. 175. Cropped, grayscale." -->

## The path used for silicon

![h:490](seekpath-slides-assets/paper-fig-03.png)

My Si path follows  
the main lines.

<!--
This figure shows the path for a face-centered cubic lattice.
My silicon run used Gamma to X to U, then K to Gamma to L to W to X.
There is a break between U and K.
The extra dashed line, X to W two, is needed only for some space groups.
My recorded silicon path does not include that extra line.

Source: Paper, Figure 3, p. 175, PDF page 36.
Project source: ../experiments/silicon/2026-11-19-band.md.
This slide connects the paper's figure to my project.
The figure is cropped from the paper and changed to grayscale.
-->

---

<!-- _footer: "My project: scripts/generate_kpath.py" -->

## Use in my app

1. Read the structure from the QE input.
2. Let SeeK-path choose the path.
3. Let QE calculate the band energies.

<!--
My script reads the structure from pwscf.in.
It calls seekpath.get_path and writes the path into a QE input file.
QE then calculates the energies along that path.
The k mesh used for SCF has a different role: it samples a volume for integration.

Source: ../../scripts/generate_kpath.py, especially main() and generate_kp_pwscf().
This slide describes my project, not a result reported in the paper.
The summary note in seekpath-summary.md records a further check:
the input cell and the basis of the returned k coordinates must agree.
This deck does not claim that this check is complete.
-->

---

<!-- _footer: "Paper: Sec. 4.3, p. 151. Scope of the method." -->

## What a path can tell us

A common path gives a useful **overview**.

It can miss features away from its lines.

Other calculation settings still need checks.

<!--
A path shows only part of k space.
The paper says we should choose a path for a specific purpose when needed.
For example, a band minimum may lie away from the selected lines.
SeeK-path also does not check the accuracy of all QE settings.

Source: Paper, Section 4.3 opening, p. 151, PDF page 12.
The point about other calculation settings is a scope explanation,
not a numerical result of this paper.
-->

---

<!-- _footer: "Paper: Sec. 6, pp. 181–182" -->

## Main points

- Crystal symmetry helps us choose band paths.
- Common rules make results easier to compare.
- SeeK-path makes the choice automatic.

<!--
The main result is a common set of points and paths based on crystallography.
The examples show why the full crystal symmetry matters.
SeeK-path makes this method easy to use in automatic calculations, including my app.

Source: Paper, Section 6, pp. 181–182, PDF pages 42–43.
-->

---

<!-- _class: reference -->
<!-- _footer: "Main source" -->

## The paper

Y. Hinuma, G. Pizzi, Y. Kumagai,  
F. Oba, and I. Tanaka

**Band structure diagram paths**  
**based on crystallography**

*Computational Materials Science* 128 (2017), 140–184

[doi.org/10.1016/j.commatsci.2016.10.015](https://doi.org/10.1016/j.commatsci.2016.10.015)

<!--
This is the main paper for this presentation.
Figures 2, 3, and 26 come from this paper.
The silicon band diagram comes from my own project.
Full paper: seekpath_research_paper.pdf.
Japanese reading notes and paper-section map: seekpath-summary.md.
-->
