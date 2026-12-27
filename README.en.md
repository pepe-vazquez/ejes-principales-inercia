[Castellano](README.md) · [Galego](README.gl.md) · **English**

# Principal axes of inertia of a plane section

An interactive web app for studying the moments of inertia, the product of inertia, the radii of gyration and the principal axes of plane sections. It was prepared as a learning tool for students of the course **Fundamentos Físicos para la Arquitectura 1** (Physical Foundations of Architecture 1) at the School of Architecture of A Coruña (Universidade da Coruña).

**Open the app:** https://pepe-vazquez.github.io/ejes-principales-inercia/?lang=en

The app consists of two files: `index.html` and `perfiles.js`, which holds the rolled-section data. It needs no installation and no server of its own, and it works in any current browser on a computer, tablet or phone.

## What it does

- **Build any section from pieces:** squares, rectangles, circles, semicircles, quarter circles and triangles (right, isosceles and free).
  - Pieces can be positive or negative (holes).
  - When moved, they snap to vertices and edges, including inclined ones (the piece rotates to become parallel if it is nearly aligned), to the axes and centroids of the other pieces and to the centroid of the rest of the section. They can be rotated and dimensioned.
  - Each piece has a **fixed point**, chosen on the canvas or in the dimension drawing: the piece grows from it when a dimension changes, rotates about it and is placed by its coordinates.
  - Multiple selection is supported. Holding **Alt** while dragging copies the piece or group, as in Rhino.
  - **Groups** (Ctrl+G / Ctrl+Shift+G): grouped pieces are selected, moved, rotated and copied together, and the group is kept when saving and exporting. **Ctrl+Shift+click** selects one piece inside the group, like a sub-object in Rhino. The group also has a fixed point, which can be a corner, a midpoint, the centre, its centroid or any point on the canvas.
  - For pieces and groups, x, y and rotation are changed by typing or with the mouse wheel, and the result is shown live.
  - **Mirror** one piece, several or a group: vertical or horizontal axis through the centroid of the section, of the selection or through an edge, or an axis through two points clicked on the canvas (**M** key). The original can be kept or mirrored in place. Pieces without their own symmetry (right and free triangles, quarter circles, angles) are mirrored and their product of inertia changes sign.
  - Overlaps are counted only once, and “Rebuild without overlaps” removes them.
- **Rolled steel sections** with the values from the Spanish steel tables (NBE EA‑95): IPE, HEB, UPN, equal-leg and unequal-leg angles, T sections and square tubes, in the most common sizes. They are added from the last button of the pieces column, like any other shape, and the series and size are chosen in the panel. They are drawn with their root fillets and can be rotated and combined with plates. Area and second moments come from the tables (for unequal-leg angles, I<sub>xy</sub> is computed from the section geometry). Rolled sections cannot overlap other pieces or have holes: if the section is not valid, the warning is shown in red and the results stay hidden until it is fixed.
- **Grouped examples** in the “Load section” menu: symmetric, asymmetric, with holes and Christmas. They include built-up sections with rolled profiles: boxed 2 UPN, boxed HEB with plates, 2 angles in T and in cross, IPE with a cover plate, crane runway beam and a built-up plate box.
- **u-v axes:** rotated with a slider, with the −5° and +5° buttons or by typing the angle; the “Axes: x-y | principal” selector jumps straight to each pair of axes. The origin can be at the centroid G or at any of the four corners of the section (point O).
- **Mohr’s circle of inertia,** with the angle θ of the principal axes and the maximum and minimum moments of inertia.
- **Radii of gyration** (i = √(I/A)) about the x-y axes, the rotated u-v axes and the principal axes.
- **Calculation tables** for the composite section, step by step: centroid, moments and radii of gyration about G with the parallel axis theorem (Steiner), about the chosen corner O, and about the principal axes (centroidal or at O).
- **The theory on one page:** rotation of axes, principal axes, parallel axis theorem, quick rules, radii of gyration, internal forces in the section and types of bending.
- **Save, export and import:**
  - “Save” keeps the section in “My sections” in this browser.
  - “Export” downloads the current section as SVG (in millimetres, with layers for pieces, holes, outline and centroid) or JSON, or a backup of all saved sections.
  - “Import” opens any of those files.
  - Sections drawn as SVG in other programs can also be imported.
- **Exercise PDF** (Export → Exercise · PDF): generates a document with the statement (dimensioned figure, table of pieces, point O with its axes and what is asked) and the results of the parts ticked: centroid, moments of inertia and radii of gyration about G and about O, and principal axes at G and at O. Results are given in tables (quantity, formula, substituted values and result), with parallel axis figures dimensioned from the bottom-left corner, a drawing of the principal axes and Mohr’s circle. Students can use it to check an exercise solved by hand. It is generated in the browser, in the active language.
- **Three languages:** Spanish, Galician and English, with the selector in the header (ES · GL · EN). See “Languages”.
- **Light and dark mode:** a button in the footer switches mode; the choice is remembered in the browser.

Results should be checked against the course material available on the virtual campus and in the course Teams group.

## Languages

- The first time, the app opens in the browser’s language (Spanish, Galician or English; any other language opens in English). After that it remembers the chosen language.
- You can link directly to a language by adding `?lang=es`, `?lang=gl` or `?lang=en` to the address.
- Numbers use each language’s format (decimal comma in Spanish and Galician, decimal point in English). SVG files exported in any language can be imported with the app in any other.

**Adding a new language.** All the texts are in the `I18N` object at the start of the second `<script>` block of `index.html`, with instructions in a comment:

1. Copy a whole block (`gl` or `en`) and paste it below.
2. Change its key to the language code: `pt`, `fr`, `it`…
3. Translate the values, never the keys. Adjust the keys that start with `_`: language name, locale for numbers and dates, decimal separator and coordinate separator.

The button for the new language appears in the header automatically. `{0}`, `{1}`… are placeholders filled with values, texts written as functions (`n=>…`) handle plurals, and any missing key falls back to Spanish.

## Repository contents

| File | Contents |
|---|---|
| `index.html` | The app: HTML, styles, code and texts in the three languages |
| `perfiles.js` | Rolled-section data (dimensions, area and second moments from the tables). To add a size, copy a row of its series |
| `README.md` | This document, in Spanish |
| `README.gl.md` | This document, in Galician |
| `README.en.md` | This document, in English |
| `LICENSE` | MIT licence |

## Publishing a new version

1. Replace `index.html` and `perfiles.js` (and the READMEs if they have changed) with the new version using **Add file → Upload files**.
2. In the commit message, give the version and what is new. For example: `v.08 – …`.
3. Optionally, create a **Release** tagged with the version.

GitHub Pages updates the published page within a minute or two.

## Version history

| Version | Date | What is new |
|---|---|---|
| v.01 | December 2026 | Predefined and custom sections, rotation of axes, Mohr’s circle and theory |
| v.02 | December 2026 | Section builder with pieces, holes and overlaps, calculation tables, saving and importing sections as JSON and SVG, and multiple selection |
| v.03 | December 2026 | Everything is built from pieces; examples grouped into symmetric, asymmetric and with holes; new asymmetric examples; Export and Import buttons; copy with Alt; mouse-wheel zoom; licence in the footer; revised theory texts and a new section on internal forces and types of bending; ±5° rotation buttons; better use on phones, including two-finger zoom; more accurate snapping between pieces; logos with transparent backgrounds and the new UDC logo; light/dark mode button; table of moments about O; origin O at any of the four corners; x-y / principal axes selector and editable angle; snapping to inclined edges; calculation of the principal moments of inertia; equilateral triangle; Mohr’s circle reduced to a point when I max = I min; Christmas examples (tree, stocking and snowman) |
| v.04 | December 2026 | App in Spanish, Galician and English, with a language selector and ready for more languages; radii of gyration in the theory, the calculation tables and the result cards; the “Lipped Z” example is renamed “Z profile with stiffening lips”; README in the three languages |
| v.05 | December 2026 | Exercise PDF with statement and selectable results, parallel axis figures dimensioned from the bottom-left corner, results tables and Mohr’s circle; the principal axes table states that C (I avg) is the centre of Mohr’s circle and R its radius |
| v.06 | December 2026 | Rolled steel sections (IPE, HEB, UPN, equal and unequal-leg angles, T and square tubes) with the data from the steel tables, in a separate file (`perfiles.js`); rolled-section button in the pieces column and series and size chosen in the panel; error warnings in red and results hidden while the section is not valid; larger piece figure, with reference points for rolled sections too; new examples with rolled sections and plates, and a revised set of examples; the principal axes angle is now called θ; mouse-wheel zoom on the canvas, centred on the cursor |
| v.07 | December 2026 | Permanent groups (Ctrl+G) and selection of one piece inside a group with Ctrl+Shift+click; snapping to the axes and centroids of the pieces and to the centroid of the rest of the section, with tracking lines; mirror with a vertical or horizontal axis through G or an edge, or through two points; mirrored pieces; fixed point chosen on the canvas for pieces and groups, which is also the centre of rotation; x, y and rotation in a single row, right-aligned, with live editing and mouse wheel for groups too |

## Development

The app was developed in December 2026, with about 14 hours of work spread over three days, iterating with Claude based on tests with the course’s own teaching material.

## Authorship and credits

- **Author:** Pepe Vázquez-Rodríguez, PhD architect, member of the educational innovation group Design of Architectural Structures. Associate Professor (Profesor titular) in Architectural Structures at the School of Architecture, Universidade da Coruña.
- The app was developed with Claude (Anthropic) as lead developer and ChatGPT as supervisor of the work.

## Licence

Distributed under the **MIT licence** (see `LICENSE`). You may copy, modify and redistribute the app freely, provided the original authorship notice is kept.

The institutional logos shown in the app belong to their respective owners and are not covered by this licence:

- Department of Architectural, Civil and Aeronautical Constructions and Structures
- School of Architecture (Escuela Técnica Superior de Arquitectura)
- Universidade da Coruña

The rolled-section values come from the tables of the Spanish standard NBE EA‑95, *Estructuras de acero en edificación* (Steel structures in buildings).

The PDF embeds a subset of the **DejaVu Sans** font, under a free licence (Bitstream Vera / DejaVu) that allows embedding and redistribution.
