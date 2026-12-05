# Benchmarking Protocol

This document defines how performance claims should be measured and reported. Historical measurements in BENCHMARK.md and ELECTRON_CORRELATION_VALIDATION.md remain tied to their recorded environments and must not be presented as fresh CI results.

## Three independent benchmark families

### Scientific accuracy

Report numerical error against an independent reference, convergence behavior, invariants, and physical-domain restrictions. Examples include analytical hydrogenic limits, independent determinant Hamiltonians, PySCF cross-checks, NIST term centroids, and published atomic HF references.

### Computational performance

Report wall-clock time, peak memory, problem size, solver iterations, thread count, hardware, software versions, and repeated-run statistics. Separate cold-start from warm-run measurements. Record median and dispersion; do not rely on a single best run.

### Browser and rendering performance

Record browser version, viewport, device-pixel ratio, WebGL renderer string, GPU/driver, software versus hardware rasterization, sample count, warm-up, and measurement protocol. SwiftShader/ANGLE results are CPU software-rendering measurements and must never be described as hardware GPU performance.

## Minimum benchmark record

| Field | Requirement |
|---|---|
| Release and commit | Exact version and source revision |
| System | Element, charge, electron count, spin, configuration |
| Method | Hamiltonian, reference, basis, active space |
| Accuracy | Reference value, absolute/relative error, tolerance |
| Runtime | Median, spread, repetitions, wall-clock |
| Memory | Peak resident memory where measurable |
| Environment | OS, CPU, GPU, RAM, runtime and dependency versions |
| Convergence | Iterations, thresholds, final convergence state |
| Rendering | Renderer, viewport, DPR, sample count, warm-up |
| Limitations | Approximation, resource cap, unsupported conditions |

Never combine scientific accuracy and speed into a single unqualified score. Do not compare unlike Hamiltonians, basis sets, active spaces, or convergence tolerances. Distinguish CPU compute time from browser rendering and GPU upload time. Publish raw machine-readable measurements with plots. Keep CI results separate from workstation/hardware-GPU results.
