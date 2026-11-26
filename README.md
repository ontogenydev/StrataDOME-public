<p align="center">
  <img src="assets/stratadome-banner.png" alt="StrataDOME" width="100%">
</p>

# StrataDOME

**Strategic Distributed Operational Mapping & Epistemics**

StrataDOME is a cross-sovereign epistemic protocol under development by [ONTOGENY](https://ontogenyai.com). It is designed to enable independently governed systems to establish and revise shared knowledge without transferring control of their protected source state to a common authority.

## Purpose

A distributed system is rarely observable in full from a single domain. Evidence held by one institution often requires context held by another. The institutions involved often operate under separate jurisdictions, security policies and local models of the world.

StrataDOME enables domains to exchange bounded representations of local knowledge. The resulting shared state guides further inquiry.

## Protocol overview

StrataDOME is designed to regulate distributed epistemic state through feedback.

Accountable participants (**Cells**) contribute attributable **Signals** under local authority. Emergent **Fields** maintain bounded shared epistemic state. Interferometric cognition evaluates contributions against existing evidence, accounts for source dependence and preserves unresolved disagreement. Changes in Field state are recorded as epistemic transitions.

A **Query** seeks information needed to resolve a gap in shared knowledge. The responding domain determines what to disclose. The Field evaluates the response and reassesses the gap. Further inquiry is subject to defined limits and stopping conditions.

Fields exchange derived contributions through governed relationships. Together with participating Cells, these relationships form the **Lattice**. The protocol is designed to reevaluate dependent conclusions when their underlying evidence changes.

Operational decisions require independent authority. An epistemic conclusion does not authorize an action.

## Computational sovereignty

Domains retain control of their protected source state and participation. Each disclosure is subject to the source's conditions. Derived contributions retain applicable restrictions, and recipients independently decide whether to accept them.

The protocol requires neither a common data owner nor a complete view of the Lattice. See the [technical overview](docs/technical-overview.md) for enforcement limits.

## Development status

The Python reference implementation includes Field state transitions, Query preparation, sovereignty checks and persistent delivery records.

End-to-end integration remains incomplete. The [2026-10-03 validation snapshot](docs/validation.md) records 81 focused tests and 10 specification and traceability checks passed.

This repository documents the architecture and its development. The implementation remains in a private repository.

## Documentation

- [Architecture](docs/architecture.md)
- [Design principles](docs/principles.md)
- [Technical overview](docs/technical-overview.md)
- [Implementation status](docs/implementation-status.md)
- [Validation evidence](docs/validation.md)

## Rights and permissions

See [COPYRIGHT.md](COPYRIGHT.md).
