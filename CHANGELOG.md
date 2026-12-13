<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PCB — repository foundation
-->

# Changelog

## [Unreleased]

Repository foundation and validation tooling are being prepared. There is no released package, layout checker, stackup solver, board-integrity analyser, qualified record schema, board design or hosted service.

### Changed

- The archive metadata titles the record "SC NEUROMORPHIC COMPUTING SYSTEMS Circuit PCB", so it names the group the repository belongs to; only the title changes.
- The development dependencies move to their newest releases: the development lock moves coverage to 7.18.0, cyclonedx-bom to 9.0.2, griffelib to 2.4.1, markdown to 3.11.4, mkdocs-material to 9.8.2, mkdocstrings to 1.0.8, mkdocstrings-python to 2.0.11, packaging to 26.4, pytest to 9.2.0, pyyaml to 6.0.4, reuse to 6.3.0, ruff to 0.17.6, types-jsonschema to 4.26.0.20261006, types-markdown to 3.11.4.20261128, types-pyyaml to 6.0.12.20261122, uv to 0.13.13 and zizmor to 1.33.1; the rejection lock moves coverage to 7.18.0; the workflows pin astral-sh/setup-uv at v10.4.2; CI installs uv 0.13.13, the locked version. The dependency and workflow receipts record what moved, and every pinned digest follows the changed files.
- The README shows the repository's header image, one badge block (CI, GitHub Sponsors, Buy Me a Coffee, the licence, REUSE, OpenSSF Best Practices), the group map linking `docs/ecosystem.md`, the page the group shares, a Standards section, and the PROTOSCIENCE, ANULUM and Fortis Studio logos at fixed heights; the brand marks are kept in `docs/assets/brand/`. `COMPLIANCE.md` and `PRACTICES.md` state, from measured facts, the standards and practices the repository implements and those planned.
- The brand marks and logos are the shared brand kit's files: their metadata is the house set (title, author, description, copyright, comment) with no tool name, and every repository of every group carries the same bytes. The decoded images are unchanged. The ANULUM logo, the Fortis Studio logo and the ANULUM company logo are owner-supplied marks like the others: `REUSE.toml` places them under `LicenseRef-Owner-Supplied-Emblem` instead of the repository licence, and that licence text names them. Every pinned size and digest follows.
- The source release v0.1.0 is archived on Zenodo. The README shows its DOI (10.5281/zenodo.24985324, all versions), `CITATION.cff` carries the version, the release date and both DOIs, and `COMPLIANCE.md` marks Semantic Versioning as implemented. The documentation policy accepts this one DOI and still refuses every other.
- `codemeta.json` describes the repository in the CodeMeta vocabulary: name, version, DOI, licence, author, repository and keywords, read from `CITATION.cff`, `.zenodo.json` and `repository-domain.json`. A test fails when the files disagree, and the repository policy requires the file and its licence sidecar.
- The documentation workflow publishes the validated documentation on GitHub Pages. Its validation job keeps read-only permissions and uploads the site it built; a new `pages` job, run only for a push to `main`, deploys that site with the pinned `actions/deploy-pages` and is the only job that holds `pages: write` and `id-token: write`. The workflow policy admits exactly that job and that upload, and refuses any other permission, environment, trigger, runner, action pin or input; `workflow-provenance.json` records both actions.
- The open Dependabot updates are adopted: the development lock moves types-markdown to 3.11.4.20261206 and types-pyyaml to 6.0.12.20261206. The dependency receipt records what moved, and every pinned digest follows the changed files.

### Security

- The development lock moves filelock from 4.2.1 to 4.3.0, which fixes the 30 security advisories pip-audit reports for 4.2.1 (filelock is a development tool dependency). The dependency receipt records what moved, and every pinned digest follows the changed files.
