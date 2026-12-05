# Visual Assets and Demonstration Capture Plan

The root README currently uses docs/assets/atoms-lab-poster.svg as project identity artwork. It is explicitly conceptual artwork, not an application screenshot or scientific result.

## Required authentic captures

1. Laboratory overview: initial application state and workspace navigation.
2. Orbital visualization: a named hydrogenic state, axes, density/probability legend, and parameter panel.
3. Dirac workspace: a relativistic spinor/density view with quantum numbers and model assumptions visible.
4. Hartree–Fock: a completed calculation with element, charge, spin, basis, reference method, convergence state, and energy.
5. Atomic Terms & CI: a term-resolved example with the fixed-orbital limitation visible.
6. Electron Correlation: a matched HF/MP2/CISD/FCI comparison with basis and resource bounds.
7. Experiment history: saved and replayed experiment, if supported in the selected release.

## Capture standards

- Use the actual deployed release or a reproducibly built release candidate.
- Prefer PNG or lossless WebP for screenshots; use short, optimized GIF/WebP only when motion communicates a real workflow.
- Capture at 1440×900 or 1920×1080; ensure text remains readable at README display size.
- Remove tokens, personal information, browser profiles, and private data.
- Record application release, commit, capture date, browser, viewport, and relevant calculation inputs.
- Never edit a scientific plot to improve apparent numerical agreement.
- Do not generate mock UI screenshots and present them as the application.

Each asset should have descriptive alt text, a short caption, a stable filename, and a link to the relevant user guide or validation record. Add it to the README only after the actual image has been captured and reviewed.
