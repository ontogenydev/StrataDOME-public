<p align="center">
  <img src="assets/stratadome-banner.png" alt="StrataDOME" width="100%">
</p>

# StrataDOME

**Strategic Distributed Operational Mapping & Epistemics**

StrataDOME is a cross-sovereign epistemic protocol under development by [ONTOGENY](https://ontogenyai.com). Its purpose is to enable independently governed systems to establish and continually revise shared knowledge without surrendering control of their protected source state to a common authority.

## Purpose

The state of a distributed system is rarely observable from any one point within it. An institution can hold evidence of a condition whose significance becomes apparent only when it is examined in relation to evidence held elsewhere. In many settings, the institutions capable of establishing that relationship operate under different jurisdictions, security policies and local models of the world.

StrataDOME addresses the problem at the level of the epistemic protocol. Participating domains exchange bounded representations of what they know and use the resulting shared state to determine where further information is needed. The intended scope extends across computational and institutional domains, including cyber-physical infrastructure. The protocol does not depend on a particular industry, model or operational application.

## Cybernetic architecture

StrataDOME is concerned with the regulation of distributed epistemic state through feedback.

An accountable participant (a **Cell**) contributes an attributable **Signal** under the authority of its domain. Where the conditions for shared cognition are established, an emergent **Field** maintains a bounded epistemic state. Receiving methods evaluate admitted Signals in relation to the evidence already represented within that Field. This process, termed *interferometric cognition*, accounts for the dependence between contributions and preserves material disagreement. Changes to the Field's state occur through recorded epistemic transitions.

The state itself informs subsequent inquiry. A material gap can give rise to a **Query** directed towards a domain capable of supplying relevant information. That domain determines what it is authorized to disclose. A substantive response returns to the receiving Field for evaluation, after which the original question is reassessed. Further inquiry is subject to explicit stopping conditions.

The same protocol can operate between Fields. Their derived contributions and governed relationships form an evolving, sparse **Lattice** through which shared knowledge can develop across contexts and scales. Corrections to earlier evidence are intended to propagate through its known dependants, allowing established conclusions to be reevaluated as their basis changes.

The feedback loop operates on epistemic state. Any use of its conclusions to initiate an operational or physical effect requires independent authority outside that loop.

## Computational sovereignty

Each domain retains control of its protected source state and the terms on which it participates. Disclosure is evaluated for the particular exchange, and a derived contribution remains subject to the applicable restrictions of its sources. The receiving domain makes its own determination about acceptance within those limits.

The architecture does not require a universal data owner or a central service with access to the entire Lattice. Its enforcement and assurance boundaries are discussed in the [technical overview](docs/technical-overview.md).

## Development status

The Python reference implementation is under active development. It includes mechanisms for governed Query formation, persistent lifecycle state, bounded delivery and receiver acknowledgement, alongside Field state transitions and operation-specific sovereignty validation.

Complete cross-node lifecycle integration has not yet been verified. The [published validation snapshot](docs/validation.md) documents 81 focused tests and 10 specification and traceability checks from a specific implementation revision. It is not a measure of end-to-end performance or deployment readiness.

This repository documents the architecture and its development. The implementation remains in a separate private repository; the public material is not yet an interoperable specification or an open-source implementation.

## Documentation

- [Architecture](docs/architecture.md): Cells, Signals, Fields, the Lattice and recursive feedback
- [Design principles](docs/principles.md): the obligations governing epistemic state and sovereign participation
- [Technical overview](docs/technical-overview.md): runtime architecture, disclosure boundaries and relationship to prior work
- [Implementation status](docs/implementation-status.md): implemented components and the integration objective
- [Validation evidence](docs/validation.md): dated results and their scope

## Rights and permissions

See [COPYRIGHT.md](COPYRIGHT.md).
