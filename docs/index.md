<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PCB — repository foundation
-->

# Circuit PCB

Circuit PCB is being built to design and check printed circuit boards: stackups, layouts bound to one compiled netlist, design rule checks, panel and test-point plans, lossless layout interchange and board integrity on field results from Circuit Fields, all deterministically. Its current executable surface is repository validation tooling. It has no installed layout checker, stackup solver, board-integrity analyser or qualified record schema.

Circuit PCB is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/sc-neurocore/blob/main/docs/ecosystem.md) shows the whole programme and where this repository sits in it.

Pre-compliance is not compliance, and a board-integrity figure is evidence only while the field result it cites is valid and converged.

Read [Architecture](ARCHITECTURE.md), [validation tooling](validation-tooling.md), [data boundaries](THREAT_MODEL.md) and the [repository boundary decision](adr/0001-repository-boundary.md).
