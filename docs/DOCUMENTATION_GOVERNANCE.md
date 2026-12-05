# Documentation Governance and Version Audit

**Audit baseline:** root README documents ATOMS v0.7.2.

Older version labels are provenance, not decoration. A historical document must not be mechanically relabeled to the latest application version.

| Document | Header/baseline | Interpretation | Required maintenance |
|---|---|---|---|
| docs/ACCURACY_MATRIX.md | v0.5.0 | Original coverage-matrix provenance; generated from current coverage source | Verify generated output and generator revision before changing header |
| docs/DATA_PROVENANCE.md | v0.6.0 | Data snapshot and provenance history | Preserve original snapshot dates/checksums; append later additions |
| docs/VERIFICATION.md | v0.7.1 | Historical verification record | Keep historical results; add a separate v0.7.2/CI record after actual execution |
| docs/SCIENTIFIC_SCOPE.md | v0.7.2 | Current documented scientific scope | Update only when supported scope changes |
| docs/ELECTRON_CORRELATION_VALIDATION.md | v0.7.2 | Correlation validation evidence | Preserve inputs, reference values, and environment |

## Verification status vocabulary

- **Verified in CI:** a specific workflow run passed on a specific commit.
- **Verified locally:** command, environment, date, and result are recorded.
- **Historical verification:** a past run is retained as provenance; it is not a current CI claim.
- **Documented, not re-executed:** procedure or result is described but was not re-run during the current audit.
- **Planned:** no implementation or evidence is claimed.

Every new scientific capability document should state its applicable release, model scope, source revision where practical, verification status, and known limitations. Dataset documentation should additionally include upstream source, license/terms, checksum, transformation, and coverage.

The legal project license and citation author metadata require explicit maintainer confirmation. Product screenshots and GIFs require authentic application captures; the current poster is conceptual artwork and no synthetic screenshots are substituted.
