<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PCB — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- board files and IPC-2581C or `KiCad` exchange files;
- fabricator capability tables and material data;
- field results, Touchstone data and equipment emission limits.

They grant no authority to:

- release fabrication data without approval;
- claim electromagnetic-compatibility or safety compliance;
- link `GPL` layout tools in-process or spend.

**Comments and embedded text are data.** Layer names, board notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Confidential customer, fabricator, export-controlled or secret-bearing material never enters this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| A board routed against a stale netlist | A layout names the compiled netlist digest it was routed against, and a different digest refuses the layout |
| High-voltage clearance or creepage too small across an isolation boundary | Rule profiles take clearance and creepage from the isolation domains and voltages that the schematic and the interlock designs declare |
| A board-integrity figure computed on an unconverged or out-of-range field solution | Every integrity record cites its field result, and that result's convergence and validity come from Circuit Fields |
| A lossy export that moves or drops copper on its way to the fabricator | Interchange is accepted only when the geometric fidelity digest is unchanged after the round trip |
| Nets without test access, so a fabrication fault cannot be found | The test-point plan states the coverage of every net and names the nets that have none |

## Residuals named, not removed

- **Fabrication tolerances.** Etching, lamination and drilling vary. Measured boards in Circuit Lab close the gap.
- **Electromagnetic compatibility.** Only accredited chamber testing establishes compliance.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
