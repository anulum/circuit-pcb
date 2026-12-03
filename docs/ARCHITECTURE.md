<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PCB — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Stackup specification | Layers, materials and impedance targets | Material values with their frequency and temperature range, and computed impedances that meet their targets |
| Layout | Board geometry bound to one compiled netlist | The netlist digest it was routed against, and footprints resolved by part identity |
| Design rule check report | Clearance, creepage, RF fencing, cryogenic stress and fabrication limits | The rule profiles applied, every check and every violation, with a verdict |
| Panel and test-point plan | Panel, fiducials, tooling, break-away and test access | The test coverage of every net, and the nets that have no test access |
| Layout interchange | `KiCad` board and IPC-2581C exchange | A geometric fidelity digest that is unchanged after the round trip |
| Power-distribution impedance report | Impedance against target, decoupling and resonances | The field result cited, its convergence, and the worst ratio to target per rail |
| DC drop and thermal report | Voltage drop, current density, temperature and cryogenic heat load | The field result cited, the worst drop and density, and the peak temperature with its uncertainty |
| Channel S-parameter witness | S-parameters, impedance bounds, return paths, crosstalk and eye margins | The extracted Touchstone data by digest, and passivity and causality evidence from Circuit Fields |
| Electromagnetic pre-compliance report | Loop areas, shielding and emission margins | The equipment owner's limit profile by digest, and every margin with its basis |

## Licence isolation

- **Separate-process layout tools.** `KiCad` (`GPL-3.0`) export and checks run strictly in a separate process. Permissive geometry, rule and integrity checkers run in-process.
- **No solver here.** Electromagnetic and thermal solvers run in Circuit Fields, under its own licence isolation.
- **Hardware design files.** Board layouts and fabrication data will be licensed under CERN-OHL-S-2.0, with REUSE annotations, when the first of them is added.

## Planned record schemas

- `circuit_pcb.stackup_spec.v1`
- `circuit_pcb.layout_ir.v1`
- `circuit_pcb.drc_report.v1`
- `circuit_pcb.panel_and_testpoint_plan.v1`
- `circuit_pcb.eda_layout_interchange.v1`
- `circuit_pcb.pdn_impedance_report.v1`
- `circuit_pcb.dc_ir_thermal_report.v1`
- `circuit_pcb.channel_sparam_witness.v1`
- `circuit_pcb.emc_precompliance_report.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
