# CI, Documentation Deployment, and Release Operations

## Automated workflows

| Workflow | Trigger | Evidence produced |
|---|---|---|
| ATOMS Quality Gates | Pull requests and pushes to `main` | TypeScript validation, Vitest suite, production build, native C++17 Debug/Release, PySCF regression tests, Playwright browser scenarios |
| Test Coverage | Pull requests | Vitest coverage report and downloadable LCOV artifact |
| Software Bill of Materials | Pull requests, pushes to `main`, version tags | CycloneDX JSON SBOM artifact |
| Documentation Site | Pull requests and pushes to `main` | MkDocs build; Pages artifact on main |

The workflows are CI checks, not a substitute for scientific review. A passing test run only validates the checks that actually ran on that commit. Skipped tests, unavailable reference data, and untested deployment targets must remain explicit.

## CI environment

- Node.js 22 for the TypeScript/Vite application.
- Python 3.11 for the isolated PySCF backend.
- C++17 compiler for native checks.
- Chromium installed by Playwright for browser-level checks.
- MkDocs Material pinned in the documentation workflow.
- CycloneDX JSON as the SBOM output format.

The scientific regression suite can be CPU-intensive. Test-only subprocess and Vitest ceilings are configured to tolerate slower hosted runners. These settings do not change production solver tolerances or application execution behavior.

## GitHub Pages activation

The documentation workflow builds the site on pull requests. Deployment is restricted to pushes to `main`.

A repository administrator must enable GitHub Pages before deployment can succeed:

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Save the setting.
4. Merge the documentation workflow to `main` only after review.
5. Confirm the `Documentation Site` workflow's deploy job succeeds.
6. Verify the published site URL in the workflow deployment environment.

The configured target URL is `https://mtabedi1390-design.github.io/atoms_V0.5/`. Until a successful deployment is observed, treat this as the intended URL, not a verified live documentation site.

## Release gates

Do not create a public release tag until all of the following are true:

- The exact release commit passes the required quality, scientific, native, browser, coverage, documentation, and SBOM checks.
- The root license and third-party data/asset terms are confirmed.
- Citation authorship and release metadata are confirmed; no placeholder DOI is used.
- Release notes distinguish newly verified results from historical validation.
- Authentic screenshots and demo captures are recorded from the exact release.
- The Docker/production deployment and public documentation site are checked.
- The SBOM and release provenance are archived with the release.

## Current limitations

This repository workflow cannot independently decide the legal project license, assert author identities, enable repository-level Pages settings, authorize a Zenodo account integration, or capture a trustworthy live application recording without access to the relevant maintainer controls and application session. Those are release gates, not silently assumed defaults.
