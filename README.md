---
title: ATOMS — Atomic Physics Laboratory
emoji: ⚛️
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 3000
pinned: false
short_description: Interactive 3D atomic physics laboratory with Schrödinger, Dirac, PySCF Hartree–Fock, LS-CI and post-HF methods.
---

<div align="center">

# ⚛️ ATOMS

### An Interactive Computational Atomic-Physics Laboratory

**Explore atomic structure, quantum states, orbitals, spectra, and many-electron physics in one scientific workspace.**

[![Release](https://img.shields.io/badge/release-v0.7.2-2563eb?style=for-the-badge)](https://github.com/mtabedi1390-design/atoms_V0.5)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL2-black?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![PySCF](https://img.shields.io/badge/PySCF-2.15.1-1f6feb?style=for-the-badge)](https://pyscf.org/)

[**Open the hosted laboratory**](https://atoms-atomic-physics-lab.onrender.com/) · [**Launch Presentation Mode**](https://atoms-atomic-physics-lab.onrender.com/?showcase=1) · [**Source code**](https://github.com/mtabedi1390-design/atoms_V0.5) · [**Documentation**](docs/)

</div>

---

> **Current project release: v0.7.2 — Post-Hartree–Fock Electron Correlation**
>
> The GitHub repository retains the historical name **atoms_V0.5**; the application and source tree have since advanced to **v0.7.2**. The repository name is not the current software version.

## Visual identity

<div align="center">

<a href="docs/assets/atoms-lab-poster.svg">
  <img src="docs/assets/atoms-lab-poster.svg" alt="ATOMS — Computational Atomic Physics Laboratory poster" width="100%" />
</a>

*ATOMS v0.7.2 — scientific identity artwork. The orbital illustration is a conceptual visualization, not a screenshot or measured output from the application.*

</div>

---

## Overview

**ATOMS** is a browser-based computational laboratory for exploring the electronic structure and physics of isolated atoms and ions. It brings interactive three-dimensional visualization together with analytical quantum-mechanical models and live numerical calculations.

The project spans two complementary levels of atomic physics:

- **One-electron quantum mechanics:** non-relativistic Schrödinger and relativistic Dirac–Coulomb states, radial wavefunctions, probability densities, transition matrix elements, and discrete spectra.
- **Many-electron atomic structure:** live Hartree–Fock calculations, Russell–Saunders term analysis, fixed-orbital LS-coupled configuration interaction, and post-Hartree–Fock electron-correlation methods.

ATOMS is designed around explicit model domains and capability checks. When a method is not available for a particular system or physical model, the application should report that limitation rather than silently substitute an unrelated approximation or fabricate a numerical result.

## At a glance

| Area | Current scope |
|---|---|
| Atomic systems | Elements with atomic number \(Z=1\ldots118\); neutral atoms and supported ions |
| Quantum models | Non-relativistic Schrödinger and relativistic Dirac–Coulomb, within their stated domains |
| 3D visualization | WebGL2, orbital probability clouds, volumetric fields, isosurfaces, and 2D slices |
| Multi-electron mean field | Live PySCF Hartree–Fock: RHF, UHF, ROHF, and spherical-average atomic HF |
| Atomic terms | Russell–Saunders \(^{2S+1}L^\pi\) enumeration and fixed-orbital LS-coupled CI |
| Electron correlation | RMP2, UMP2, ROMP2, RCISD, UCISD, and bounded FCI/CASCI |
| Experiment records | IndexedDB persistence, replay, cancellation, and JSON import/export |
| Execution | Browser application with an optional local Python scientific backend |

## Scientific workspaces

ATOMS currently organizes its functionality into **11 connected workspaces**.

| Workspace | Purpose |
|---|---|
| **1. Workbench** | Interactive 3D atomic visualization, Monte Carlo probability clouds, Schrödinger/Dirac display modes, volumetric orbitals, and isosurfaces |
| **2. Atomic Systems** | Construct atoms and ions, select isotopes and nuclear models, configure electron count, and inspect solver compatibility |
| **3. Quantum States** | Explore non-relativistic \((n,l,m_l,m_s)\) and relativistic Dirac \((n,\kappa,j,m_j)\) states and radial properties |
| **4. Energy Structure** | Compare Schrödinger and Sommerfeld–Dirac energies, fine-structure trends, ionization data, and reference Hartree–Fock energies |
| **5. Transitions** | Evaluate one-electron electric-dipole (E1) selection rules, matrix elements, oscillator strengths, and Einstein A coefficients |
| **6. Spectroscopy** | Build discrete Lyman, Balmer, Paschen, or custom spectra and compare hydrogenic results with NIST reference data |
| **7. Hartree–Fock** | Run live multi-electron PySCF calculations with supported determinant and spherical-average reference methods |
| **8. Atomic Terms & CI** | Enumerate LS terms, select symmetry blocks, construct configuration-state functions, and run fixed-orbital LS-coupled CI |
| **9. Electron Correlation** | Run supported MP2, CISD, and bounded FCI/CASCI calculations with resource preflight and matched-method comparisons |
| **10. Analysis** | Inspect radial distributions, 2D spatial slices, expectation values, and atomic-data coverage |
| **11. Experiment History** | Store, inspect, replay, cancel, import, and export scientific experiment records |

The workspaces share a common laboratory state and result model. Visualization, numerical execution, and persistence are separated so that a calculation can be inspected without making the rendering layer responsible for the underlying physics.

## Scientific capabilities

### One-electron quantum mechanics

- Analytical non-relativistic hydrogenic Schrödinger solutions, including radial functions, angular states, radial nodes, expectation values, and probability current.
- Relativistic point-Coulomb Dirac solutions with large and small radial spinor components and the corresponding angular spinors.
- Reduced-mass scaling for supported finite-nuclear-mass one-electron models.
- Non-relativistic and Dirac E1 transition analysis, polarization channels, oscillator strengths, and spontaneous-emission rates.
- Discrete vacuum hydrogenic spectra with explicit comparison to NIST reference values.

These are model-specific results. The hydrogenic analytical solvers describe one-electron Coulomb systems; they are not substitutes for correlated many-electron atomic calculations.

### Multi-electron Hartree–Fock — v0.7.0

The live Hartree–Fock backend uses **PySCF 2.15.1**, **libcint**, and **Basis Set Exchange 0.12**.

Supported reference models are kept distinct:

- **RHF:** restricted closed-shell determinant reference.
- **UHF:** unrestricted determinant reference, including spin diagnostics.
- **ROHF:** restricted open-shell determinant reference.
- **AtomSphAverageRHF:** spherical-average fractional-occupation ensemble for atomic configurations.

The interface exposes supported atomic configurations, basis-set selection, SCF controls, convergence diagnostics, radial and angular checks, and spatial orbital/density fields.

The spherical-average atomic HF model is an ensemble construction. It is not interchangeable with a pure spin eigenstate or a conventional single-determinant reference for post-HF correlation.

### Atomic terms and LS-coupled CI — v0.7.1

The Atomic Terms & CI workspace provides:

- Russell–Saunders term enumeration \(^{2S+1}L^\pi\).
- Equivalent-shell term structure, Racah seniority where supported, and multi-shell angular-momentum coupling.
- Selection of target \(L\), \(S\), and parity symmetry blocks.
- Configuration-state-function construction and Slater–Condon Hamiltonian diagonalization.
- Single-configuration, valence-active-space, valence-plus-virtual, and custom configuration workflows.
- Numerical cross-checks against PySCF FCI for supported cases and comparisons with documented reference data.

**Important method boundary:** the implemented LS-CI solver uses fixed radial orbitals. It does **not** perform multiconfiguration Hartree–Fock (MCHF) radial-orbital optimization.

### Post-Hartree–Fock electron correlation — v0.7.2

The Electron Correlation workspace adds live PySCF calculations using supported single-determinant references:

| Method | Reference / implementation |
|---|---|
| **RMP2** | Restricted second-order Møller–Plesset perturbation theory |
| **UMP2** | Unrestricted second-order Møller–Plesset perturbation theory |
| **ROMP2** | Restricted-open-shell MP2 |
| **RCISD** | Restricted configuration interaction with singles and doubles |
| **UCISD** | Unrestricted configuration interaction with singles and doubles |
| **FCI / CASCI** | Direct full CI and bounded complete-active-space CI |

The workflow includes basis and frozen-core selection, determinant/amplitude preflight estimates, bounded resource limits, multi-root options where supported, spin diagnostics, and matched cross-method comparisons.

The implementation explicitly distinguishes method properties: MP2 is perturbative and non-variational; CISD is variational but not size-extensive; FCI is exact only within the selected finite orbital space and configuration sector.

**Important method boundary:** determinant-based MP2, CISD, and FCI results are not automatically LS-term-resolved. The Electron Correlation workspace reports this distinction; use Atomic Terms & CI for the implemented \(L^2\), \(S^2\), and parity-resolved workflow.

## Visualization and application architecture

The application combines a React/TypeScript interface with a Three.js/WebGL2 renderer and a separate scientific execution layer.

- **3D rendering:** seeded Monte Carlo probability sampling, volumetric field visualization, Marching Tetrahedra isosurfaces, and 2D spatial slices.
- **Off-main-thread computation:** Web Workers process sampling, visualization, and experiment tasks to reduce main-thread blocking.
- **Scientific provider registry:** providers declare their supported systems and states before calculations are dispatched.
- **Python computational bridge:** Express 5 exposes guarded local API routes and invokes the PySCF backends.
- **Experiment persistence:** IndexedDB stores experiment definitions, execution records, results, and provenance; optional Firebase integration supports cloud-related features.

### High-level calculation flow

~~~mermaid
flowchart TD
    A[React / TypeScript UI] --> B[Domain Models and Validation]
    B --> C[Physics Provider Registry]
    C --> D[Experiment Runner]
    D --> E[Web Worker]
    E --> F{Calculation Type}
    F -->|Analytical one-electron| G[Schrodinger / Dirac Providers]
    F -->|Hartree-Fock| H[Express API]
    F -->|LS-Coupled CI| H
    F -->|Electron Correlation| H
    H --> I[Python Scientific Backend]
    I --> J[PySCF / libcint / Basis Set Exchange]
    G --> K[Typed Results]
    J --> K
    K --> L[Visualization and Analysis]
    K --> M[IndexedDB Experiment Store]
~~~

### Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript 5.9, Vite 7 |
| 3D graphics | Three.js 0.170, WebGL2 |
| UI styling | Tailwind CSS 4 |
| Application server | Node.js 22, Express 5 |
| Scientific runtime | Python, PySCF 2.15.1, libcint |
| Basis sets and numerical libraries | Basis Set Exchange 0.12, NumPy, SciPy, h5py |
| Testing | Vitest, Playwright, C++17 native test suite |
| Persistence | IndexedDB; optional Firebase integration |
| Deployment | Multi-stage Docker image |

## Installation and local execution

ATOMS has two execution modes. **Full Local Scientific Mode** enables the live Python/PySCF solvers. **Static / Viewer Mode** supports the client-side tools and bundled data, but cannot execute the live Python backends.

### Requirements

- Node.js **22 recommended**.
- Python **3.10 or newer**.
- A supported Linux, macOS, or Windows/WSL environment.
- A modern browser with WebGL2 support for 3D visualization.
- Native build tools for the C++17 test suite.

### 1. Get the source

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

The setup script provisions an isolated Python environment and installs the pinned scientific dependencies, including PySCF and Basis Set Exchange. It also performs a small backend smoke test.

### 4. Start the full laboratory

~~~bash
npm run dev
~~~

Open **http://127.0.0.1:3000** in a WebGL2-capable browser.

The development server starts Express with Vite middleware. The Python-backed Hartree–Fock, LS-CI, and electron-correlation endpoints become available when the scientific environment is detected successfully.

### Static / Viewer Mode

To build the frontend bundle:

~~~bash
npm run build
npm run preview
~~~

A static preview can run client-side analytical solvers, term enumeration, visualization, and bundled-data workflows. Live PySCF calculations require the Express server and Python backend; the application reports those capabilities as unavailable in static-only mode rather than generating placeholder results.

## Configuration

The server supports the following environment variables:

| Variable | Purpose | Default |
|---|---|---|
| **PORT** | HTTP server port | **3000** |
| **ATOMS_HOST** | HTTP bind address | **127.0.0.1** |
| **ATOMS_PYTHON** | Explicit Python executable for the scientific backends | Auto-detected local environment |

For a container or managed hosting environment, the server must bind to the externally reachable interface. The Dockerfile configures **ATOMS_HOST=0.0.0.0** and uses the platform-provided **PORT** when available.

Example:

~~~bash
ATOMS_HOST=0.0.0.0 PORT=3000 npm run dev
~~~

## API surface

The Express server exposes capability-discovery and calculation routes for each live scientific backend.

| Backend | Capabilities | Calculation |
|---|---|---|
| Hartree–Fock | **GET /api/hf/capabilities** | **POST /api/hf/calculate** |
| LS-coupled CI | **GET /api/ls/capabilities** | **POST /api/ls/calculate** |
| Electron correlation | **GET /api/correlation/capabilities** | **POST /api/correlation/calculate** |

Capability responses describe whether the relevant Python engine is available and which calculation features can be used. Calculation endpoints validate request payloads and protect the local execution boundary with Host/Origin checks. Cross-origin protection should not be removed or replaced with permissive wildcard CORS.

## Validation and tests

The repository includes TypeScript, numerical, native-core, backend, and browser-level test suites. Run the checks relevant to the code you change.

~~~bash
# TypeScript validation
npm run typecheck

# Lint/type validation (currently mapped to the TypeScript compiler)
npm run lint

# C++17 native core tests (Debug and Release)
npm run test:native

# Vitest suite
npm test

# Production frontend build
npm run build

# Full-stack browser tests
npm run test:browser
~~~

The scientific documentation records method-specific checks, limiting cases, energy identities, independent determinant-space comparisons, spin diagnostics, and reference comparisons. Test commands above are instructions to reproduce validation locally; they are not a claim that every command has been executed in every deployment environment.

## Scientific scope and known limitations

Scientific scope is deliberately explicit. The following capabilities are **not implemented in v0.7.2** and must not be inferred from similarly named workflows:

- Self-consistent MCHF or CASSCF radial-orbital optimization.
- Coupled-cluster methods such as CCSD, CCSD(T), or EOM-CCSD.
- Multi-reference perturbation methods such as NEVPT2 or CASPT2.
- Multi-electron relativistic Dirac–Fock, MCDHF, or RCI calculations.
- Multi-electron spin–orbit and Breit–Pauli fine-structure splitting.
- Multi-electron optical transition and spectroscopy calculations.
- QED corrections, Lamb shifts, hyperfine structure, and external-field Stark/Zeeman solvers.
- Finite-nucleus numerical radial solvers and plasma/collision physics.

Other limits are solver-specific: basis-set coverage differs by element; LS-CI and determinant-CI have explicit system and resource ceilings; FCI is bounded by the selected determinant space. Consult the method documentation before interpreting a result outside a benchmarked domain.

## Data provenance and scientific references

ATOMS uses a combination of analytical models, numerical calculations, and curated reference datasets. The repository documentation describes provenance, coverage, and method limits for each data source.

- [NIST Atomic Spectra Database](https://physics.nist.gov/asd/) — evaluated atomic energy levels, configurations, and spectral reference data.
- [NIST Fundamental Physical Constants](https://physics.nist.gov/cuu/Constants/) — physical-constant reference.
- [Basis Set Exchange](https://www.basissetexchange.org/) — basis-set definitions used by the PySCF workflows.
- [PySCF](https://pyscf.org/) — electronic-structure computation framework.
- [CIAAW](https://ciaaw.org/atomic-weights.htm) — standard atomic weights.
- [Three.js](https://threejs.org/) — 3D rendering framework.

See [Data Provenance](docs/DATA_PROVENANCE.md), [Scientific Scope](docs/SCIENTIFIC_SCOPE.md), and the [118-element Accuracy Matrix](docs/ACCURACY_MATRIX.md) before treating a displayed value as a benchmarked result.

## Documentation

| Document | Description |
|---|---|
| [User Guide](docs/USER_GUIDE.md) | Workspace walkthrough and application modes |
| [Architecture](docs/ARCHITECTURE.md) | Software layers, computation flow, and module map |
| [Scientific Scope](docs/SCIENTIFIC_SCOPE.md) | Implemented physics and explicit method boundaries |
| [API Reference](docs/API_REFERENCE.md) | Backend endpoint and request/response reference |
| [Developer Guide](docs/DEVELOPER_GUIDE.md) | Local development, backend setup, and extension patterns |
| [Data Provenance](docs/DATA_PROVENANCE.md) | Sources, dataset provenance, and limitations |
| [Accuracy Matrix](docs/ACCURACY_MATRIX.md) | Element coverage and evidence classification |
| [Validation](docs/VALIDATION.md) | Numerical and software validation overview |
| [Electron Correlation Methods](docs/ELECTRON_CORRELATION_METHODS.md) | MP2, CISD, FCI, and CASCI method notes |
| [Electron Correlation Validation](docs/ELECTRON_CORRELATION_VALIDATION.md) | Reference cases and measured numerical checks |
| [Atomic LS-CI](docs/LS_COUPLED_CI.md) | Fixed-orbital LS-coupled configuration interaction |

## Repository layout

~~~text
.
├── src/
│   ├── app/                 # Application state and laboratory orchestration
│   ├── components/          # Workspaces and UI components
│   ├── data/                # Atomic datasets and reference snapshots
│   ├── domain/              # Typed atomic systems, states, and observables
│   ├── experiments/         # Experiment lifecycle, validation, and persistence
│   ├── numerics/            # Numerical methods and isosurface extraction
│   ├── physics/             # Solvers, providers, transitions, and spectroscopy
│   ├── render/              # Three.js rendering
│   ├── sampling/             # Probability and spatial sampling
│   └── workers/             # Background computation workers
├── science/
│   ├── hf_backend.py
│   ├── ls_ci_backend.py
│   ├── correlation_backend.py
│   └── requirements.txt
├── scripts/                 # Setup, data generation, and native tests
├── tests/                   # Browser and integration tests
├── docs/                    # Scientific, architecture, and user documentation
├── server.ts                # Express API and Python process boundary
├── Dockerfile               # Multi-stage production container
└── package.json
~~~

## Contributing

Issues, reproducible bug reports, scientific corrections, and pull requests are welcome.

For scientific changes, please include:

1. The physical model and validity domain.
2. The numerical method, basis, and relevant solver settings.
3. An independent reference, limiting case, convergence check, or analytical identity.
4. Tests that cover both valid inputs and unsupported-domain rejection.
5. Documentation of approximations and known limitations.

Please avoid presenting a method as more general, more accurate, or more physically complete than its implemented Hamiltonian and numerical space justify.

## License

A root-level project license file is not currently present in this repository. Do not assume that the repository contents are licensed for reuse or redistribution until a project license is explicitly added. Third-party libraries and bundled datasets remain subject to their own terms.

---

<div align="center">

**ATOMS — Atomic Physics Laboratory**

*From quantum states to many-electron structure.*

[Repository](https://github.com/mtabedi1390-design/atoms_V0.5) · [Hosted application](https://atoms-atomic-physics-lab.onrender.com/)

</div>
