# ATOMS Roadmap

This roadmap separates capabilities documented as present in the current release from research directions that are not yet implemented. A planned item is not a capability claim.

## Current documented release: v0.7.2

| Area | Status | Scope boundary |
|---|---|---|
| One-electron Schrödinger states | Implemented | Point-Coulomb one-electron Hamiltonian; stated finite-mass scaling |
| One-electron Dirac states | Implemented | Point-Coulomb Dirac model and critical-domain restrictions |
| E1 transitions and discrete spectroscopy | Implemented | One-electron electric-dipole scope |
| Multi-electron Hartree–Fock | Implemented | RHF, UHF, ROHF, and spherical-average ensemble mode |
| LS term enumeration | Implemented | Angular-momentum and parity analysis within documented configurations |
| Fixed-orbital LS-coupled CI | Implemented | Fixed radial orbitals; not MCHF/CASSCF orbital optimization |
| Post-HF correlation | Implemented | MP2, CISD, bounded FCI/CASCI with explicit resource ceilings |
| 118-element reference coverage | Data-dependent | Evidence class varies by observable; see docs/ACCURACY_MATRIX.md |

## Research directions — not yet supported

| Direction | Status | Evidence required before claiming support |
|---|---|---|
| Multiconfiguration orbital optimization (MCHF/MCSCF) | Research | Defined variational functional, orbital optimization, independent atomic benchmarks, convergence tests |
| Multi-electron relativistic MCDHF/RCI | Research | Validated relativistic Hamiltonian, spinor basis, angular algebra, independent GRASP/peer-reviewed comparisons |
| Spin–orbit-resolved multi-electron spectroscopy | Research | Fine-structure Hamiltonian, level assignments, transition operators, NIST comparisons |
| External-field effects (Stark/Zeeman) | Research | Field-dependent Hamiltonians, gauge/limit tests, validated spectra |
| Plasma and collision physics | Research | Scattering/collision models, plasma approximations, independent benchmarks |
| QED and high-precision corrections | Research | Explicit correction terms, uncertainty budgets, reference calculations |
| Larger-scale correlation and scalable solvers | Research | Complexity analysis, memory estimates, benchmark suite, stable resource controls |

## Release discipline

A roadmap item moves to Implemented only after a precise scientific specification, implementation, independent validation, automated regression/failure tests, explicit limitations, and a versioned release record are available. Future version numbers and target dates are intentionally not promised.
