# ATOMS Release Checklist

This checklist is a release process specification. A checked item must be backed by an actual result or configuration, not an intention.

## Scientific and software verification

- [ ] Supported scientific scope and exclusions reviewed against the implementation.
- [ ] Typecheck, unit/integration, native Debug/Release, PySCF scientific, browser E2E, and production build checks pass on the release commit.
- [ ] Independent numerical references, tolerances, and known limitations are recorded.
- [ ] No unconverged result or unsupported approximation is presented as validated.

## Supply chain and security

- [ ] Dependency updates reviewed; vulnerable dependencies assessed.
- [ ] CycloneDX SBOM generated and archived for the exact release commit.
- [ ] Secrets and deployment credentials checked; no credentials included in artifacts.
- [ ] Third-party code, datasets, and visual assets have verified license/terms and attribution.

## Documentation and archival

- [ ] README version, changelog, roadmap, and scientific scope are consistent.
- [ ] Historical verification records remain clearly dated and are not represented as current CI.
- [ ] Authentic application screenshots and demo video identify the release and calculation inputs.
- [x] Project license is confirmed: Apache-2.0, present in the root `LICENSE` file.
- [x] `CITATION.cff` includes maintainer-confirmed author, ORCID, title, repository, license, and current software version.
- [ ] Release date is added to citation metadata only when the exact version is tagged/released.
- [ ] GitHub–Zenodo archive is configured and the release DOI is verified.
- [ ] Release tag and GitHub release notes are created after all checks pass.

## Deployment

- [ ] Production container build and server smoke tests pass.
- [ ] Deployment health is checked on the actual hosting platform.
- [ ] Documentation portal build passes; GitHub Pages deployment is verified if enabled.
- [ ] Hugging Face synchronization workflow succeeds if the Space is maintained for this release.

## Release record

Record the exact tag, commit SHA, release date, CI run URLs, SBOM artifact, benchmark environment, validation documents, DOI (if issued), and deployment URLs.
