# Contributing to ATOMS

ATOMS is a research-oriented computational atomic-physics project. Scientific correctness, explicit scope, and reproducibility take priority over feature count.

## Scientific contributions

Document the Hamiltonian and assumptions, numerical method, basis and active space, validity domain, independent evidence, failure behavior, and data provenance. Do not describe fixed-orbital LS-CI as MCHF/CASSCF or determinant-based CI as LS-term-resolved unless the relevant angular-momentum eigenstates are explicitly constructed and verified.

## Software contributions

Preserve the separation between domain models, physics providers, experiment orchestration, workers, rendering, persistence, and Python/C++ backends. Keep pull requests focused. Include tests for normal, boundary, and failure cases; update documentation and changelog where needed. Never include secrets, local environments, generated bundles, or private data.

## Local validation

```bash
npm install
npm run typecheck
npm test
npm run test:native
npm run build
npm run test:browser
python -m unittest science.test_correlation_backend -v
```

Run the commands relevant to your change and report exactly which passed. The Python backend requires science/requirements.txt; Playwright requires Chromium.