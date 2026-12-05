---
title: ATOMS — Computational Atomic Physics Laboratory
emoji: ⚛️
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 3000
pinned: false
short_description: An interactive computational laboratory for quantum states, atomic structure, spectroscopy, Hartree–Fock, LS-CI and electron correlation.
---

<div align="center">

# ⚛️ ATOMS

### COMPUTATIONAL ATOMIC PHYSICS LABORATORY

**From quantum states and relativistic wavefunctions to many-electron atomic structure and electron correlation.**

A research-oriented, browser-based environment for computational atomic physics — combining analytical quantum models, numerical electronic-structure methods, interactive 3D visualization, and inspectable scientific workflows.

<br/>

[![Release](https://img.shields.io/badge/release-v0.7.2-2563eb?style=for-the-badge)](https://github.com/mtabedi1390-design/atoms_V0.5)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Quality Gates](https://github.com/mtabedi1390-design/atoms_V0.5/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/mtabedi1390-design/atoms_V0.5/actions/workflows/quality.yml)
[![Coverage](https://github.com/mtabedi1390-design/atoms_V0.5/actions/workflows/coverage.yml/badge.svg?branch=main)](https://github.com/mtabedi1390-design/atoms_V0.5/actions/workflows/coverage.yml)
[![Documentation](https://github.com/mtabedi1390-design/atoms_V0.5/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/mtabedi1390-design/atoms_V0.5/actions/workflows/docs.yml)
[![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL2-black?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![PySCF](https://img.shields.io/badge/PySCF-2.15.1-1f6feb?style=for-the-badge)](https://pyscf.org/)
[![Python](https://img.shields.io/badge/Python-Scientific%20Backend-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Multi--stage-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

<br/>

[**Launch laboratory**](https://atoms-atomic-physics-lab.onrender.com/) ·
[**Hugging Face Space**](https://huggingface.co/spaces/Mosesstaff/atoms-quantum-lab) ·
[**Source code**](https://github.com/mtabedi1390-design/atoms_V0.5) ·
[**Documentation portal**](https://mtabedi1390-design.github.io/atoms_V0.5/) ·
[**Documentation source**](docs/) ·
[**Release history**](CHANGELOG.md)

</div>

---

> **Current software version: `v0.7.2` — Post-Hartree–Fock Electron Correlation**
>
> The repository retains the historical name `atoms_V0.5`. This is a repository-name artifact, not the current application version.

## Project identity

<div align="center">

<a href="docs/assets/atoms-lab-poster.svg">
  <img src="docs/assets/atoms-lab-poster.svg" alt="ATOMS — Computational Atomic Physics Laboratory" width="100%" />
</a>

*Project identity artwork. The orbital illustration is conceptual artwork; it is not presented as a screenshot, numerical result, or measured output from the application.*

</div>

## What is ATOMS?

**ATOMS** is an interactive computational laboratory for investigating the electronic structure of atoms and ions. It connects several layers of atomic physics inside one browser-based application:

- **Quantum mechanics:** analytical hydrogenic Schrödinger states and relativistic point-Coulomb Dirac states.
- **Atomic structure:** electronic configurations, quantum-state descriptions, energy structure, and reference data.
- **Radiative processes:** one-electron electric-dipole transitions, angular-momentum selection rules, oscillator strengths, and spontaneous-emission rates.
- **Many-electron theory:** live Hartree–Fock calculations using PySCF, Russell–Saunders term analysis, and fixed-orbital LS-coupled configuration interaction.
- **Electron correlation:** supported MP2, CISD, and bounded FCI/CASCI calculations.
- **Scientific visualization:** interactive 3D probability clouds, volumetric fields, isosurfaces, radial plots, and 2D spatial slices.
- **Reproducible experiments:** typed experiment definitions, execution records, provenance, cancellation, persistence, and JSON import/export.

ATOMS is not intended to make every atomic method appear universally applicable. Its architecture is organized around explicit Hamiltonians, model domains, solver capabilities, and method-specific limitations. Unsupported calculations should be rejected or reported as unavailable rather than silently replaced by a physically different approximation.

## At a glance

| Dimension | Current implementation |
|---|---|
| Application | Browser-based computational laboratory |
| Atomic domain | Atomic-number domain represented for `Z = 1…118`; solver and dataset coverage is method-dependent |
| Laboratory workspaces | 11 connected workspaces |
| Quantum models | Hydrogenic Schrödinger and point-Coulomb Dirac |
| 3D rendering | Three.js, WebGL2, probability sampling, volumetric fields, isosurfaces |
| Many-electron mean field | PySCF RHF, UHF, ROHF, and spherical-average atomic HF |
| Atomic term structure | LS-term enumeration and fixed-orbital LS-coupled CI |
| Electron correlation | RMP2, UMP2, ROMP2, RCISD, UCISD, bounded FCI/CASCI |
| Experiment platform | Workers, IndexedDB, cancellation, replay, JSON bundles |
| Scientific data | NIST-derived references, CODATA constants, basis-set data, curated datasets |
| Deployment | Multi-stage Docker image; Node.js/Express and Python scientific runtime |

**Coverage is not uniform across methods.** The existence of an element in the periodic-table interface does not imply that every solver, basis, observable, or reference dataset supports that element. See the [Accuracy and Coverage Matrix](docs/ACCURACY_MATRIX.md).

---

## Contents

- [Scientific workspaces](#scientific-workspaces)
- [Physics and computational methods](#physics-and-computational-methods)
- [Scientific boundaries](#scientific-boundaries)
- [Coverage and reference data](#coverage-and-reference-data)
- [Validation and numerical evidence](#validation-and-numerical-evidence)
- [Software architecture](#software-architecture)
- [Technology stack](#technology-stack)
- [Quick start](#quick-start)
- [Execution modes](#execution-modes)
- [Configuration and API](#configuration-and-api)
- [Testing and verification](#testing-and-verification)
- [Documentation map](#documentation-map)
- [Repository structure](#repository-structure)
- [Data provenance and scientific references](#data-provenance-and-scientific-references)
- [Development and contributions](#development-and-contributions)
- [License](#license)

---

## Scientific workspaces

ATOMS currently contains **11 connected workspaces** sharing a common laboratory state and experiment model.

| # | Workspace | Scientific purpose |
|---:|---|---|
| 01 | **Workbench** | Interactive 3D atomic states, probability clouds, volumetric representations, isosurfaces, and visualization controls |
| 02 | **Atomic Systems** | Atom and ion construction, isotope selection, nuclear-model metadata, electron count, and solver compatibility |
| 03 | **Quantum States** | Non-relativistic `(n, l, m_l, m_s)` and relativistic Dirac `(n, κ, j, m_j)` state descriptions |
| 04 | **Energy Structure** | Hydrogenic energy models, relativistic fine-structure trends, ionization references, and supported Hartree–Fock comparisons |
| 05 | **Transitions** | One-electron E1 selection rules, angular factors, dipole matrix elements, oscillator strengths, and Einstein A coefficients |
| 06 | **Spectroscopy** | Discrete hydrogenic Lyman, Balmer, Paschen, and custom spectral series |
| 07 | **Hartree–Fock** | Live PySCF mean-field calculations with restricted, unrestricted, restricted-open-shell, and spherical-average atomic references |
| 08 | **Atomic Terms & CI** | LS-term enumeration, configuration-state functions, symmetry blocks, and fixed-orbital LS-coupled CI |
| 09 | **Electron Correlation** | MP2, CISD, and resource-bounded FCI/CASCI calculations |
| 10 | **Analysis** | Radial distributions, expectation values, spatial slices, solver diagnostics, and data-coverage inspection |
| 11 | **Experiment History** | Persistent experiment records, result inspection, replay, cancellation, and JSON bundle import/export |

The interface is divided into workspaces, but the scientific model is not intended to be fragmented. Typed domain objects, provider declarations, experiment schemas, and structured results connect the user interface to the numerical engines.

## Physics and computational methods

### 1. One-electron quantum mechanics

#### Schrödinger–Coulomb model

The non-relativistic hydrogenic engine provides analytical solutions for one-electron Coulomb systems, including:

- Radial wavefunctions and radial probability distributions.
- Complex spherical harmonics and real tesseral representations.
- Magnetic-sublevel and nodal-structure analysis.
- Bound-state energies and expectation values.
- Reduced-mass scaling for supported finite-nuclear-mass cases.
- Probability-current quantities and numerical integration checks.

The exactness of these results is conditional on the stated one-electron Coulomb Hamiltonian. They are not many-electron solutions.

#### Dirac–Coulomb model

The relativistic one-electron engine provides point-Coulomb Dirac solutions within its mathematical domain:

- Large and small radial spinor components, `P_{nκ}(r)` and `Q_{nκ}(r)`.
- Relativistic angular spinors.
- Sommerfeld–Dirac energy structure and fine-structure splitting.
- Relativistic expectation values and normalization diagnostics.
- Explicit domain checks for supercritical or otherwise unsupported parameter combinations.

The implemented analytical model is a point-Coulomb one-electron treatment. It must not be interpreted as a general finite-nucleus, multi-electron Dirac–Fock, or QED solver.

### 2. Multi-electron Hartree–Fock — `v0.7.0`

The live Hartree–Fock backend uses **PySCF 2.15.1**, **libcint**, and **Basis Set Exchange 0.12**.

| Reference | Physical interpretation | Important distinction |
|---|---|---|
| **RHF** | Restricted Hartree–Fock | Closed-shell single-determinant reference |
| **UHF** | Unrestricted Hartree–Fock | Spin-dependent orbitals; spin contamination must be assessed |
| **ROHF** | Restricted open-shell Hartree–Fock | Open-shell determinant reference with shared spatial-orbital constraints |
| **AtomSphAverageRHF** | Spherical-average atomic Hartree–Fock | Fractional-occupation ensemble, not a pure spin eigenstate |

The workspace exposes supported atomic configurations, basis selection, SCF controls, convergence diagnostics, energy decomposition, orbital information, and spatial density fields.

The spherical-average atomic model is deliberately distinguished from determinant references. It is not automatically a valid reference for the implemented MP2/CISD/FCI correlation workflows.

### 3. Atomic terms and LS-coupled CI — `v0.7.1`

The Atomic Terms & CI workspace implements:

- Russell–Saunders term enumeration, `^{2S+1}L^π`.
- Equivalent-shell microstate and term-structure analysis.
- Racah seniority where supported.
- Multi-shell angular-momentum coupling.
- Selection of target `L`, `S`, and parity blocks.
- Configuration-state-function (CSF) construction.
- Slater–Condon Hamiltonian construction and diagonalization.
- Single-configuration, valence-active-space, valence-plus-virtual, and custom-configuration workflows.
- Cross-checks against PySCF determinant FCI for supported CAS-complete cases.

**Method boundary:** this is a **fixed-radial-orbital LS-CI** implementation. It does not optimize radial orbitals and is not MCHF or CASSCF.

### 4. Post-Hartree–Fock electron correlation — `v0.7.2`

The Electron Correlation workspace adds PySCF-backed post-Hartree–Fock methods using supported single-determinant references.

| Method | Family | Key property |
|---|---|---|
| **RMP2** | Restricted second-order Møller–Plesset perturbation theory | Perturbative and non-variational |
| **UMP2** | Unrestricted MP2 | Unrestricted reference; spin diagnostics remain relevant |
| **ROMP2** | Restricted-open-shell MP2 | Open-shell perturbative correlation |
| **RCISD** | Restricted singles-and-doubles CI | Variational in the selected space, but not size-extensive |
| **UCISD** | Unrestricted singles-and-doubles CI | Unrestricted determinant-space treatment |
| **FCI** | Full configuration interaction | Exact only within the selected finite orbital and determinant space |
| **CASCI** | Complete-active-space CI | Exact diagonalization within the selected active space and chosen orbital basis |

The workflow includes basis and frozen-core selection, resource preflight estimates, bounded determinant-space execution, supported multi-root options, spin diagnostics, and matched-method comparisons.

The implementation enforces important reference boundaries. In particular, the spherical-average fractional-occupation atomic HF ensemble is not silently accepted as a conventional single-determinant MP2/CISD/FCI reference.

---

## Scientific boundaries

Scientific claims in ATOMS are tied to the implemented Hamiltonian, basis, solver, and configuration space. The following capabilities are **not implemented in `v0.7.2`** and must not be inferred from similarly named features:

- Self-consistent MCHF or CASSCF radial-orbital optimization.
- Coupled-cluster methods such as CCSD, CCSD(T), or EOM-CCSD.
- Multi-reference perturbation methods such as NEVPT2 or CASPT2.
- General multi-electron relativistic Dirac–Fock, MCDHF, or RCI calculations.
- Multi-electron spin–orbit and Breit–Pauli fine-structure splitting.
- General multi-electron optical transition and spectroscopy calculations.
- QED corrections, Lamb shifts, and hyperfine-structure solvers.
- General external-field Stark/Zeeman solvers.
- Finite-nucleus numerical radial solvers and plasma/collision physics.

Additional method-specific restrictions apply:

- Hydrogenic analytical solvers describe one-electron Coulomb systems.
- Hartree–Fock results depend on the selected reference, basis, and convergence state.
- Spherical-average atomic HF is an ensemble model, not a spin-pure determinant.
- Fixed-orbital LS-CI does not perform orbital optimization.
- Determinant-based MP2, CISD, and FCI results are not automatically LS-term-resolved.
- MP2 is not variational; CISD is not size-extensive.
- FCI is not an exact solution in an infinite basis: it is exact only within the selected finite orbital/configuration space.
- Basis-set coverage and resource limits vary by element and method.

For a detailed provider-by-provider account, see [Scientific Scope](docs/SCIENTIFIC_SCOPE.md), [Accuracy Matrix](docs/ACCURACY_MATRIX.md), and the method-specific documentation.

## Coverage and reference data

ATOMS represents the periodic-table domain through `Z = 1…118`, but scientific coverage must be read by observable and provider rather than inferred from the periodic table alone.

The current coverage registry distinguishes evidence classes such as evaluated reference data, computed-and-validated results, basis-limited calculations, qualitative approximations, predictions, and unavailable data.

| Data or method | Documented coverage | Interpretation |
|---|---|---|
| Atomic configurations, ground terms, and first ionization energies | NIST ASD-derived neutral-atom records through `Z = 108`, with unavailable/predicted distinctions explicitly represented | Reference-data coverage, not a claim that every entry is a live solver result |
| Lobato et al. Dirac–Fock total radial density | `Z = 1…118` | Total spherical density; not a table of individual subshell orbitals or orbital energies |
| Bundled PySCF HF radial-density datasets | Selected atoms: H, He, C, N, O, and Ne | Non-relativistic, basis-limited reference calculations |
| Hydrogenic analytical states | One-electron Coulomb systems | Exact within the implemented analytical Hamiltonian and domain |
| Slater-style browser model | Qualitative subshell estimates over its declared domain | Approximation; not a correlated many-electron calculation |

The full element-by-element table, evidence labels, and provider limitations are maintained in the [118-element Accuracy Matrix](docs/ACCURACY_MATRIX.md).

## Validation and numerical evidence

ATOMS separates software verification from scientific validation. A passing software test does not, by itself, establish physical accuracy outside the tested model and parameter domain.

### Electron-correlation benchmarks — `v0.7.2`

The dedicated [Electron Correlation Validation Report](docs/ELECTRON_CORRELATION_VALIDATION.md) records measured PySCF 2.15.1 results and independent checks.

Selected documented benchmarks:

| Case | Result | What it checks |
|---|---:|---|
| He / 6-31G | `FCI = -2.870162138818… Ha` | Agreement with an independently assembled `4 × 4` Slater-determinant Hamiltonian |
| He / cc-pVDZ | `RCISD` and `FCI` correlation energies agree within `1 × 10⁻¹¹ Ha` | Two-electron singlet exactness of the singles-and-doubles space |
| H / cc-pVDZ | Correlation energy is zero within `1 × 10⁻¹² Ha` for supported single-electron limits | One-electron limiting behavior |
| Be / cc-pVDZ | `E(FCI) < E(RCISD) < E(HF)` | Variational ordering in the selected basis |
| Ne / cc-pVDZ | FCI blocked before allocation at `4,008,004` determinants | Resource-safety guard |
| He₂ / 100 Bohr | CISD size-consistency deviation: `+0.00012885 Ha` | Explicit demonstration of CISD non-size-extensivity |

These are finite-basis computational benchmarks, not claims of agreement with the exact nonrelativistic infinite-basis atomic energy.

### Previously verified software baseline — `v0.7.1`

The [Scientific & Software Validation Report](docs/VALIDATION.md) records a verified `v0.7.1` baseline:

| Check | Recorded result for `v0.7.1` |
|---|---:|
| TypeScript typecheck | 0 compilation errors |
| C++17 native checks | 340 checks, 0 failures in Debug and Release |
| Vitest | 141 / 141 tests across 18 files |
| Playwright | 27 / 27 browser scenarios |
| Production frontend build | Completed; `dist/index.html` reported at 2.12 MB |
| Production server smoke check | HTTP 200 on the documented HF and LS capability routes and an LS-CI calculation |

**Version qualification:** these aggregate suite counts are explicitly from the `v0.7.1` validation report. They are not presented as a fresh full-suite run against `v0.7.2`. The correlation-specific report separately documents the `v0.7.2` backend and benchmark checks.

For detailed numerical tolerances, limiting cases, independent comparisons, and test scope, consult [Validation](docs/VALIDATION.md), [Electron Correlation Validation](docs/ELECTRON_CORRELATION_VALIDATION.md), [Atomic Term Validation](docs/ATOMIC_TERM_VALIDATION.md), and [Multi-Electron Validation](docs/MULTI_ELECTRON_VALIDATION.md).

---

## Software architecture

ATOMS uses a layered architecture to keep physical models, numerical providers, experiment orchestration, rendering, and persistence from becoming one coupled subsystem.

### System overview

~~~mermaid
flowchart TB
    U["User Interface<br/>React 19 · TypeScript"] --> D["Typed Atomic & Quantum Domain"]
    D --> V["Validation & Provider Registry"]
    V --> E["Experiment Definitions and Runner"]
    E --> W["Worker / Execution Boundary"]
    W --> Q{"Calculation family"}
    Q --> S["Analytical Schrödinger / Dirac"]
    Q --> A["Express API"]
    A --> P["Python Scientific Backends"]
    P --> H["PySCF · libcint · Basis Set Exchange"]
    S --> R["Typed Scientific Results"]
    H --> R
    R --> X["3D / 2D Visualization and Analysis"]
    R --> I["Experiment Store"]
    I --> J["IndexedDB · JSON Bundles"]
~~~

### Architectural responsibilities

| Layer | Responsibility |
|---|---|
| **Presentation** | React workspaces, controls, plots, and scientific result inspection |
| **Domain** | Atomic systems, isotopes, quantum states, units, and typed observables |
| **Physics providers** | Solver selection, validity domains, analytical models, and numerical dispatch |
| **Numerics and sampling** | Radial integration, angular algebra, probability sampling, isosurface extraction, and spatial slices |
| **Experiment platform** | Versioned definitions, scheduling, execution lifecycle, cancellation, structured results, and provenance |
| **Worker layer** | Off-main-thread sampling and experiment tasks where supported |
| **Scientific backend** | Express API boundary and Python/PySCF calculations |
| **Persistence** | IndexedDB experiment storage and schema-validated JSON bundles |
| **Rendering** | Three.js/WebGL2 visualization, separate from the underlying physical model |

### Computational execution

The client-side analytical solvers and the Python-backed methods have different execution paths.

- Analytical one-electron calculations are dispatched through the TypeScript physics-provider layer.
- Sampling and supported visualization tasks can execute in Web Workers.
- Hartree–Fock, LS-CI, and electron-correlation requests use the Express API and Python scientific backends.
- Experiment records preserve definitions and execution/result metadata for inspection and replay.
- Capability endpoints allow the client to discover whether a live backend is available.

The rendering layer visualizes structured results; it is not the source of the physical calculation.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript 5.9, Vite 7 |
| 3D rendering | Three.js 0.170, WebGL2 |
| UI styling | Tailwind CSS 4 |
| Application server | Node.js 22, Express 5 |
| Scientific runtime | Python, PySCF 2.15.1, libcint |
| Basis sets | Basis Set Exchange 0.12 |
| Numerical libraries | NumPy, SciPy, h5py |
| Testing | Vitest, Playwright, C++17 native checks |
| Persistence | IndexedDB; optional Firebase integration |
| Packaging | Multi-stage Docker build |
| Hosting integration | Hugging Face Space synchronization workflow; hosted application link above |

---

## Quick start

### Requirements

For the full local scientific environment:

- Node.js **22**.
- Python **3.10 or newer**.
- `pip` and Python virtual-environment support.
- A modern browser with **WebGL2** support.
- Native C++17 build tools for the native test suite.
- A supported Linux, macOS, or Windows/WSL environment.

### 1. Clone the repository

~~~bash
git clone https://github.com/mtabedi1390-design/atoms_V0.5.git
cd atoms_V0.5
~~~

### 2. Install JavaScript dependencies

~~~bash
npm install
~~~

### 3. Provision the Python scientific backend

~~~bash
bash scripts/setup_python_backend.sh
~~~

The setup script provisions an isolated Python environment, installs the pinned scientific dependencies, and performs a backend smoke test.

### 4. Start the integrated laboratory

~~~bash
npm run dev
~~~

Open:

~~~text
http://127.0.0.1:3000
~~~

The development server runs Express with Vite middleware. Python-backed Hartree–Fock, LS-CI, and electron-correlation endpoints become available when the scientific environment is detected successfully.

### Build the frontend

~~~bash
npm run build
npm run preview
~~~

A static frontend preview supports the client-side analytical, visualization, and bundled-data workflows. It does **not** provide live Python/PySCF calculations. Those require the Express server and scientific runtime.

---

## Execution modes

| Mode | Available functionality | Requirement |
|---|---|---|
| **Full Local Scientific Mode** | Client-side analytical solvers, visualization, and live Python-backed HF, LS-CI, and correlation calculations | Node.js server plus configured Python scientific backend |
| **Static / Viewer Mode** | Client-side analytical models, bundled data, visualization, and supported browser workflows | Built frontend and WebGL2-capable browser |
| **Containerized Mode** | Production frontend, Express API, and isolated PySCF scientific runtime | Docker-compatible environment |

When a Python backend is absent, live calculations should be reported as unavailable rather than replaced by fabricated or placeholder numerical results.

## Configuration and API

### Environment variables

| Variable | Purpose | Default |
|---|---|---|
| `PORT` | HTTP listening port | `3000` |
| `ATOMS_HOST` | HTTP bind address | `127.0.0.1` |
| `ATOMS_PYTHON` | Explicit Python executable for scientific backends | Runtime auto-detection |

For containerized or managed hosting, the service must bind to the externally reachable interface. The Dockerfile configures `ATOMS_HOST=0.0.0.0` and uses the configured port.

Example:

~~~bash
ATOMS_HOST=0.0.0.0 PORT=3000 npm run dev
~~~

### HTTP API

| Backend | Capability discovery | Calculation |
|---|---|---|
| Hartree–Fock | `GET /api/hf/capabilities` | `POST /api/hf/calculate` |
| LS-coupled CI | `GET /api/ls/capabilities` | `POST /api/ls/calculate` |
| Electron correlation | `GET /api/correlation/capabilities` | `POST /api/correlation/calculate` |

Capability responses describe backend availability and supported features. Calculation endpoints validate request payloads and apply Host/Origin checks to the local computational boundary.

**Security note:** do not remove the Host/Origin validation or replace it with permissive wildcard CORS as a deployment workaround. Configure the deployment boundary deliberately.

See the [API Reference](docs/API_REFERENCE.md) for request schemas, response structures, and implementation details.

---

## Testing and verification

Run the checks relevant to the code being changed.

~~~bash
# TypeScript validation
npm run typecheck

# The repository's lint script currently maps to TypeScript compilation
npm run lint

# C++17 native checks (Debug and Release)
npm run test:native

# Vitest unit and integration suite
npm test

# Production frontend build
npm run build

# Full-stack browser tests
npm run test:browser
~~~

Additional project commands:

~~~bash
# Regenerate the atomic-data artifacts
npm run data:build

# Regenerate the element-coverage matrix
npm run data:matrix

# Export supported Hartree–Fock reference datasets
npm run data:hf

# Run the benchmark script
npm run bench
~~~

A command listed here is a reproducible instruction, not a claim that it has been executed in the current environment. See the version-qualified validation reports for recorded results.

---

## Documentation map

The repository contains dedicated scientific, software, and operational documentation. The most relevant entry points are grouped below.

### Start here

| Document | Purpose |
|---|---|
| [User Guide](docs/USER_GUIDE.md) | Workspaces, navigation, and execution modes |
| [Architecture](docs/ARCHITECTURE.md) | Software layers, module map, and data flow |
| [Scientific Scope](docs/SCIENTIFIC_SCOPE.md) | Implemented models and explicit exclusions |
| [API Reference](docs/API_REFERENCE.md) | TypeScript domain and server API |
| [Developer Guide](docs/DEVELOPER_GUIDE.md) | Local development and extension patterns |

### Physics and numerical methods

| Document | Purpose |
|---|---|
| [Schrödinger Engine](docs/SCHRODINGER_ENGINE.md) | Hydrogenic non-relativistic model |
| [Dirac Engine](docs/DIRAC_ENGINE.md) | Relativistic one-electron model |
| [Physics Models](docs/PHYSICS_MODELS.md) | Model definitions and validity boundaries |
| [Quantum States](docs/QUANTUM_STATES.md) | State representation and quantum numbers |
| [Units and Constants](docs/UNITS_AND_CONSTANTS.md) | Units, constants, and conversions |
| [Transitions](docs/TRANSITIONS.md) | One-electron transition theory |
| [Spectroscopy](docs/SPECTROSCOPY.md) | Discrete spectral-series implementation |
| [Orbitals and Density](docs/ORBITALS_AND_DENSITY.md) | Orbital and density representations |
| [Basis Sets](docs/BASIS_SETS.md) | Basis-set support and limitations |
| [SCF Convergence](docs/SCF_CONVERGENCE.md) | Hartree–Fock convergence behavior |
| [Multi-Electron Hartree–Fock](docs/MULTI_ELECTRON_HARTREE_FOCK.md) | HF reference models and implementation |
| [Atomic Term Structure](docs/ATOMIC_TERM_STRUCTURE.md) | LS terms and angular-momentum structure |
| [CSF Generation](docs/CSF_GENERATION_AND_ANGULAR_MOMENTUM.md) | Configuration-state functions and coupling |
| [Fixed-Orbital LS-CI](docs/LS_COUPLED_CI.md) | LS-coupled CI implementation and resource limits |
| [Electron Correlation Methods](docs/ELECTRON_CORRELATION_METHODS.md) | MP2, CISD, FCI, and CASCI |
| [Electron Correlation User Guide](docs/ELECTRON_CORRELATION_USER_GUIDE.md) | Correlation workspace usage |

### Evidence, data, and audits

| Document | Purpose |
|---|---|
| [Accuracy Matrix](docs/ACCURACY_MATRIX.md) | Element-by-element coverage and evidence classes |
| [Scientific Validation](docs/VALIDATION.md) | Verified `v0.7.1` software and scientific baseline |
| [Electron Correlation Validation](docs/ELECTRON_CORRELATION_VALIDATION.md) | Measured `v0.7.2` correlation benchmarks |
| [Atomic Term Validation](docs/ATOMIC_TERM_VALIDATION.md) | LS-CI and term-structure validation |
| [Multi-Electron Validation](docs/MULTI_ELECTRON_VALIDATION.md) | Hartree–Fock cross-checks |
| [Data Provenance](docs/DATA_PROVENANCE.md) | Upstream sources, dataset scope, and provenance |
| [Data Registry](docs/DATA.md) | Bundled datasets and their use |
| [Verification](docs/VERIFICATION.md) | Verification notes and procedures |
| [Repository Audit](docs/REPOSITORY_AUDIT.md) | Repository-level audit material |
| [Architecture Decisions](docs/ARCHITECTURE_DECISIONS.md) | Recorded architectural decisions |
| [Reproducibility](docs/REPRODUCIBILITY.md) | Proposed calculation provenance manifest; not yet emitted by runtime |
| [Benchmarking Protocol](docs/BENCHMARKING.md) | Accuracy, compute, and rendering measurement standards |
| [CI and Release Operations](docs/CI_AND_RELEASE.md) | Automated checks, Pages activation, and release gates |
| [Documentation Governance](docs/DOCUMENTATION_GOVERNANCE.md) | Historical version labels and verification status policy |
| [Visual Assets](docs/VISUAL_ASSETS.md) | Authentic screenshot and demonstration capture plan |
| [Citation and DOI](docs/RELEASE_CITATION.md) | Citation metadata and Zenodo release workflow |
| [Roadmap](ROADMAP.md) | Current scope and future research directions |
| [Changelog](CHANGELOG.md) | Version history and implementation record |

---

## Repository structure

~~~text
.
├── .github/
│   ├── workflows/            # Quality gates, coverage, docs, SBOM, and HF synchronization
│   └── dependabot.yml        # Automated dependency update proposals
├── data/                     # Bundled scientific data and source snapshots
├── docs/
│   ├── assets/               # Project identity artwork and visual assets
│   └── ...                   # Scientific, software, validation, and governance documents
├── native/                   # C++17 numerical core
├── schemas/                  # Proposed machine-readable calculation provenance schemas
├── science/                  # Python scientific backends and requirements
├── scripts/                  # Setup, data generation, benchmarks, and tests
├── src/
│   ├── app/                  # Laboratory orchestration
│   ├── components/           # Workspaces and UI components
│   ├── data/                 # Atomic datasets and reference snapshots
│   ├── domain/               # Atomic systems, quantum states, and units
│   ├── experiments/          # Experiment lifecycle and persistence
│   ├── firebase/             # Optional cloud integration
│   ├── numerics/              # Numerical algorithms and isosurface extraction
│   ├── physics/              # Solvers, providers, transitions, spectroscopy
│   ├── render/                # Three.js rendering
│   ├── sampling/              # Probability and spatial sampling
│   ├── science/               # Scientific provider and coverage integration
│   ├── state/                 # Application state
│   ├── utils/                 # Shared utilities
│   └── workers/               # Background computation workers
├── tests/
│   └── browser/               # Playwright end-to-end scenarios
├── CITATION.cff              # Software citation metadata and ORCID
├── CODE_OF_CONDUCT.md        # Community standards
├── CONTRIBUTING.md           # Contribution and scientific review requirements
├── Dockerfile                # Multi-stage production container
├── LICENSE                   # Apache License 2.0
├── mkdocs.yml                # Documentation portal configuration
├── ROADMAP.md                # Supported scope and research directions
├── SECURITY.md               # Vulnerability reporting policy
├── SUPPORT.md                # Support and issue-reporting guidance
├── server.ts                 # Express API and Python process boundary
├── package.json              # Scripts and JavaScript dependencies
└── CHANGELOG.md               # Version history
~~~

---

## Data provenance and scientific references

ATOMS combines analytical models, numerical calculations, and curated reference datasets. The source, transformation, coverage, and limitations of each dataset should be inspected before interpreting a value as a benchmark.

Principal external references and dependencies include:

- [NIST Atomic Spectra Database](https://physics.nist.gov/asd/) — evaluated atomic energy levels, configurations, and ionization reference data.
- [NIST Fundamental Physical Constants](https://physics.nist.gov/cuu/Constants/) — physical-constant reference.
- [CODATA](https://physics.nist.gov/cuu/Constants/) — reference constants used in the documented unit and physical models.
- [Basis Set Exchange](https://www.basissetexchange.org/) — basis-set definitions used by the PySCF workflows.
- [PySCF](https://pyscf.org/) — electronic-structure computation framework.
- [CIAAW](https://ciaaw.org/atomic-weights.htm) — standard atomic weights.
- [Three.js](https://threejs.org/) — 3D rendering framework.

The repository includes pinned source snapshots and provenance notes for selected datasets. See [Data Provenance](docs/DATA_PROVENANCE.md) and [Data Registry](docs/DATA.md).

## Development and contributions

Contributions are welcome in the form of reproducible bug reports, scientific corrections, tests, documentation improvements, and focused pull requests.

For changes to a scientific method, include:

1. **Physical model:** Hamiltonian, assumptions, and validity domain.
2. **Numerical method:** algorithm, basis, grid, quadrature, and solver settings as applicable.
3. **Evidence:** an independent reference, analytical limit, convergence study, invariant, or cross-method comparison.
4. **Failure behavior:** tests for unsupported inputs, resource limits, and non-converged calculations.
5. **Provenance:** source and version information for external data.
6. **Documentation:** explicit approximations and known limitations.

For software changes, preserve the separation between domain models, physics providers, experiment orchestration, rendering, and persistence. Avoid introducing UI dependencies into the core physical-model layer.

Scientific pull requests should not describe a method as more general, more accurate, or more physically complete than its implemented Hamiltonian and computational space justify.

## License and citation

The project-owned ATOMS materials in this repository are licensed under the **Apache License 2.0**; see the [full license text](LICENSE). The license grant does not relicense third-party dependencies, bundled datasets, fonts, or other assets, which remain subject to their respective licenses and terms. Review provenance and attribution before redistributing those materials.

The machine-readable [`CITATION.cff`](CITATION.cff) records the confirmed author **Muhammad Taha Abedi**, ORCID [0009-0003-8385-3833](https://orcid.org/0009-0003-8385-3833), project title, repository, license, and current documented version `0.7.2`. **No DOI has been minted yet.** See [Citation and Archival Release Workflow](docs/RELEASE_CITATION.md) for the Zenodo release process.

The documentation portal is configured in `mkdocs.yml`; publication to GitHub Pages requires the repository Pages setting and a successful deployment workflow run.

---

<div align="center">

### ATOMS — Computational Atomic Physics Laboratory

*Quantum states. Atomic structure. Numerical evidence.*

[Launch application](https://atoms-atomic-physics-lab.onrender.com/) ·
[Explore source](https://github.com/mtabedi1390-design/atoms_V0.5) ·
[Read the documentation](docs/)

</div>
