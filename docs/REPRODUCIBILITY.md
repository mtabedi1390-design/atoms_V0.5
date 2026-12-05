# Reproducibility and Calculation Provenance

**Status:** documentation and schema proposal. The current application is not claimed to emit this manifest automatically.

A numerical result is interpretable only when its model, inputs, computational settings, software environment, and convergence status can be reconstructed. A screenshot or final energy value alone is not a reproducibility record.

## Required record fields

- Project release and exact source commit.
- Calculation identifier and UTC timestamp.
- Atomic number, electron count, charge, spin/multiplicity, and electronic configuration.
- Hamiltonian, nuclear model, relativistic treatment, and physical-constants convention.
- Method, reference determinant/ensemble, basis-set name/version, frozen-core definition, active space, and root count.
- Numerical thresholds, maximum iterations, solver, and convergence status.
- Total energy and its unit for successful calculations; reference/correlation components and the energy-identity residual where relevant.
- SHA-256 digest of the canonical input payload and one or more stable dataset/source identifiers.
- Runtime versions (Node.js, Python, PySCF, NumPy, SciPy, libcint, Basis Set Exchange), operating system, architecture, and hardware.
- Warnings, rejected approximations, resource-limit checks, and failure messages.

## Proposed JSON Schema

The machine-readable draft is in https://github.com/mtabedi1390-design/atoms_V0.5/blob/main/schemas/experiment-manifest.schema.json. It is an external schema proposal, not a claim that the current UI or API produces such records.

## Scientific interpretation

Record Hartree and eV explicitly; distinguish total, reference, and correlation energies; record whether a state is determinant-based or LS-term-resolved and whether orbitals were fixed or optimized. Mark unconverged and approximate outputs. Reproducibility and validation are separate evidence dimensions.

## Acceptance criteria for future runtime integration

1. A calculation can export a manifest alongside its numerical output.
2. The manifest validates against the versioned schema.
3. A replay test reconstructs the calculation from stored inputs and environment metadata.
4. Hashes detect modified inputs and reference datasets.
5. Missing provenance fields are explicit rather than silently inferred.
