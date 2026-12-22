<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PCB — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of Circuit PCB is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Stackup.** Layers and materials are stated with their frequency and temperature dependence, and with the impedance targets the layout must meet.
2. **Layout.** Placements, copper and vias are bound to the compiled netlist from Circuit Schematics by its digest, and to footprints from Circuit Components by part identity.
3. **Rules.** Design rule checks apply clearance and creepage for high voltage and the isolation domains from the schematic. They also apply RF via fencing, cryogenic stress keep-outs and the fabricator's limits.
4. **Board integrity.** Power-distribution impedance, DC drop and temperature, channels and electromagnetic pre-compliance are computed from field results that Circuit Fields produces and qualifies. Each result states the field solution and convergence evidence it rests on.
5. **Release inputs.** Panel and test-point plans and the lossless layout interchange go to Circuit Assembly, which builds the fabrication and assembly packs.

## Ownership

**This project owns** the planned Circuit PCB records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| part identity, footprints and models | Circuit Components |
| schematics, the compiled netlist, isolation domains and the power tree | Circuit Schematics |
| electromagnetic and thermal field solving and its convergence | Circuit Fields |
| interlock, high-voltage, cryogenic, RF and bio-signal circuit design | Circuit Power And Interlocks |
| fabrication and assembly release packs and test-netlist equivalence proofs | Circuit Assembly |
| sign-off and external compliance certificate tracking | Circuit Acceptance |

## Interpretation

- **Pre-compliance is not compliance.** Simulated emissions and impedance checks do not replace accredited electromagnetic-compatibility testing.
- **No result outlives its field solution.** A board-integrity figure is evidence only while the field result it cites is valid and converged.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
