<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PCB — repository foundation
-->

<p align="center">
  <img src="docs/assets/circuit-pcb_header.png" width="1280" alt="Circuit PCB: Printed circuit board stackups, geometry, design rule checks, panels and board integrity">
</p>

# Circuit PCB

[![Repository correctness](https://github.com/anulum/circuit-pcb/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/circuit-pcb/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/circuit-pcb)](https://api.reuse.software/info/github.com/anulum/circuit-pcb)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17618/badge)](https://www.bestpractices.dev/projects/17618)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24985324.svg)](https://doi.org/10.5281/zenodo.24985324)

Circuit PCB is being built to design and check printed circuit boards, deterministically and without machine learning in any decision. It covers:

- stackups with frequency- and temperature-dependent materials;
- the board geometry itself;
- design rule checks for clearance and creepage, RF, cryogenic stress and manufacturability;
- panel and test-point plans;
- lossless layout interchange;
- board integrity: power-distribution impedance, DC drop and temperature, high-speed and RF channels, and electromagnetic pre-compliance.

Every field solution it needs comes from Circuit Fields.

Circuit PCB is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

This checkout contains repository validation tooling and documentation only. Full foundation qualification is in progress. There is no installed layout checker, stackup solver, board-integrity analyser or qualified record schema.

**What does not exist yet:**

- a stackup or layout model, or a design rule checker;
- a panel, test-point or interchange tool;
- a board-integrity analyser;
- a registered runtime record schema;
- any board design.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Stackup specification | Dielectric, copper and prepreg layers, with permittivity and loss tangent over frequency and temperature, thermal expansion, roughness and controlled-impedance targets |
| Layout | Outline, cut-outs, keep-outs, placements, copper pours, tracks, vias, differential pairs and fan-out, bound to one compiled netlist |
| Design rule check report | Clearance and creepage for high voltage, RF via fencing, cryogenic thermal-stress keep-outs and fabrication limits |
| Panel and test-point plan | Panel array, fiducials, tooling holes, break-away tabs and score lines, and test-point coverage of every net |
| Layout interchange | Lossless `KiCad` board and IPC-2581C exchange, with a geometric fidelity digest |
| Power-distribution impedance report | Impedance against its target over frequency, decoupling sensitivity and plane resonances |
| DC drop and thermal report | Voltage drop, current density in tracks and vias, board temperature and, for cryogenic boards, the heat load per stage |
| Channel S-parameter witness | S-parameters, impedance bounds, return-path breaks, crosstalk and eye margins of high-speed and RF channels |
| Electromagnetic pre-compliance report | Loop areas, shielding, and the margin to the equipment owner's emission and interference limits |

**Static imports:** only Circuit Core and Circuit Technology.

**Records read without importing domain code:**

| Source | Records consumed |
|---|---|
| Circuit Core and Circuit Technology | entity references, design views, approvals, technology profiles and board profiles |
| Circuit Components | footprints, 3D bodies and behavioural models |
| Circuit Schematics | the compiled netlist, isolation domains and the power-tree budget |
| Circuit Fields | electromagnetic and thermal field results; this repository runs no solver of its own |
| Circuit Power And Interlocks | clearance, creepage and separation demands of interlock, high-voltage, cryogenic, RF and bio-signal circuits |

**Capability registration and handoffs:**

- It registers its tool-profile manifest with Circuit Core.
- It feeds:
  - layouts, stackups and panel plans to Circuit Assembly for fabrication and assembly release packs;
  - board-integrity results to Circuit Acceptance;
  - test-point plans to Circuit Lab;
  - field-study requests to Circuit Fields.

**Explicit non-claims and operating boundaries:**

- Every geometry, rule and integrity check is deterministic and uses no machine learning.
- `KiCad` (`GPL-3.0`) executes strictly as a separate child process over file boundaries.
- A field solution used here is only as valid as its convergence evidence from Circuit Fields.
- Pre-compliance results never substitute for accredited electromagnetic-compatibility testing.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every future domain artefact will carry:

- the platform's common provenance envelope;
- its source and environment digests;
- its confidentiality compartment;
- its explicit verification boundary.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

**Not claimed:**

- a hosted service or released package;
- a board sign-off, a fabricated board or a compliance certificate.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). Hardware design files, such as board layouts and fabrication data, will be licensed under CERN-OHL-S-2.0 when the first of them is added. A commercial licence is available for both through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-03. Requests for permission: contact the
rightsholder through the contact listed in this repository.
