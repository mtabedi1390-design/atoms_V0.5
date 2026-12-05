# ATOMS Documentation

ATOMS is a browser-based computational atomic-physics laboratory connecting analytical one-electron quantum models, multi-electron electronic-structure methods, electron correlation, scientific data, and interactive visualization.

## Start here

- [Project README](https://github.com/mtabedi1390-design/atoms_V0.5/blob/main/README.md) — project identity, capabilities, evidence, installation, and repository map.
- [User guide](USER_GUIDE.md) — operating the laboratory.
- [Scientific scope](SCIENTIFIC_SCOPE.md) — supported Hamiltonians, methods, and explicit exclusions.
- [Architecture](ARCHITECTURE.md) — software and computational layers.
- [Developer guide](DEVELOPER_GUIDE.md) — development and testing.

## Scientific methods

The current documented release is v0.7.2. It includes one-electron Schrödinger and Dirac models, one-electron E1 transitions and spectroscopy, multi-electron Hartree–Fock, LS-term enumeration, fixed-orbital LS-coupled CI, and bounded post-Hartree–Fock correlation. Each method has a restricted validity domain; consult Scientific Scope and the relevant validation record before interpreting outputs.

## Evidence and reproducibility

- [Accuracy matrix](ACCURACY_MATRIX.md) distinguishes evaluated, computed, approximate, predicted, and unavailable data.
- [Scientific validation](VALIDATION.md) and [electron-correlation validation](ELECTRON_CORRELATION_VALIDATION.md) record method-specific evidence.
- [Data provenance](DATA_PROVENANCE.md) identifies source snapshots and transformations.
- [Reproducibility proposal](REPRODUCIBILITY.md) defines a target calculation manifest; it is not yet emitted by the application.
- [Benchmarking protocol](BENCHMARKING.md) separates scientific accuracy, compute performance, and browser rendering.

## Project governance

See the [roadmap](ROADMAP.md), [documentation governance](DOCUMENTATION_GOVERNANCE.md), [citation workflow](RELEASE_CITATION.md), and [visual asset capture plan](VISUAL_ASSETS.md). The root project license is Apache-2.0, and `CITATION.cff` records the maintainer-confirmed author Muhammad Taha Abedi and ORCID 0009-0003-8385-3833. A release date and DOI will be added only after a versioned archival release is verified.
