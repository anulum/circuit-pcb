<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PCB — repository foundation
-->

# Decision: keep board design, its rules and its board-integrity results in Circuit PCB

## Context

A printed circuit board joins many concerns:

- the schematic's connectivity;
- the parts' footprints;
- the fabricator's limits;
- high-voltage clearance and isolation;
- RF and cryogenic constraints;
- the electrical and thermal behaviour of the copper itself.

When layout and board-integrity analysis live apart, an analysis can be run on a board that no longer exists. When they solve their own fields, two solvers can disagree with nobody accountable.

## Decision

**What Circuit PCB owns:**

- stackup specification;
- layout;
- design rule check report;
- panel and test-point plan;
- layout interchange;
- power-distribution impedance report;
- DC drop and thermal report;
- channel S-parameter witness;
- electromagnetic pre-compliance report.

**What it imports:** only Circuit Core and Circuit Technology.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| part identity, footprints and models | Circuit Components |
| schematics, the compiled netlist, isolation domains and the power tree | Circuit Schematics |
| electromagnetic and thermal field solving and its convergence | Circuit Fields |
| fabrication and assembly release packs | Circuit Assembly |
| sign-off and external compliance certificate tracking | Circuit Acceptance |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checkers, analyses, board designs or fabricated boards.

**Architectural consequences:**

- Board integrity lives with the board, and field solving stays in Circuit Fields, so each integrity record cites one qualified field result.
- `KiCad` runs strictly in a separate process.
- Board layouts take the CERN-OHL-S-2.0 licence when they are added.
