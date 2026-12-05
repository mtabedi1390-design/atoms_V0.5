# Citation and Archival Release Workflow

**Status:** workflow specification; no DOI is claimed or minted by this document.

## Citation metadata required

Before adding a valid CITATION.cff, the project maintainer must confirm the preferred author name(s) or collective author entity, canonical project title and repository URL, release date and version for the first citable release, preferred citation format, and any associated publication/preprint. Do not infer a person's legal name or email from a GitHub handle. Do not create a placeholder DOI.

## Recommended archival sequence

1. Confirm the repository's public license and third-party asset/data terms.
2. Enable the GitHub–Zenodo integration for this repository.
3. Verify that Zenodo is configured to archive tagged releases.
4. Create a versioned release tag only after tests and release notes are complete.
5. Confirm the archived record, metadata, and generated DOI on Zenodo.
6. Add the DOI to CITATION.cff, README, and release notes.
7. Cite the exact release DOI, not a mutable main branch URL.

Once metadata and DOI are confirmed, provide both the preferred human-readable citation and a BibTeX entry. Until then, cite the source repository and exact release tag without inventing bibliographic fields.
