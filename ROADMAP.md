<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PCB — repository foundation
-->

# Roadmap

## Current foundation

**Being qualified:**

- repository identity and legal texts;
- architecture and governance;
- native documentation;
- dedicated validation tools.

**Domain capabilities and claims:** empty.

## Capability milestones

1. **The nine planned v1 record schemas with golden fixtures.** Five are for the board (`stackup_spec`, `layout_ir`, `drc_report`, `panel_and_testpoint_plan`, `eda_layout_interchange`) and four for board integrity (`pdn_impedance_report`, `dc_ir_thermal_report`, `channel_sparam_witness`, `emc_precompliance_report`).
2. **Stackup and layout models and design rule checks.** They come with clearance and creepage from isolation domains, and with `KiCad` and IPC-2581C exchange in a separate process with a fidelity digest.
3. **Panel and test-point plans with net coverage.**
4. **Board integrity on field results from Circuit Fields.** It covers power-distribution impedance, DC drop and temperature, channels and electromagnetic pre-compliance.

**Enrolled with every implementation change:**

- strict native typing and linting;
- native documentation;
- meaningful statement and branch coverage;
- affected boundary tests and benchmarks.

**Requires its own evidence and explicit approval:**

- fabrication release, through Circuit Assembly and Circuit Manufacturing;
- the first hardware design file, which brings the CERN-OHL-S-2.0 licence text and its REUSE annotations;
- public activation and release.

No availability date is promised. No performance, yield or productivity gain is promised either.
