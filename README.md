<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stratadome-banner.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/stratadome-banner-light.svg">
    <img src="assets/stratadome-banner-light.svg" alt="StrataDOME" width="100%">
  </picture>
</h1>

**Strategic Distributed Operational Mapping & Epistemics**

StrataDOME is a cybernetic protocol for maintaining a shared, recursively reevaluated assessment across independently governed systems. [ONTOGENY](https://ontogenyai.com) develops the Python reference implementation.

## Purpose

StrataDOME coordinates data acquisition and epistemic exchange across sovereign boundaries. Each participating Domain decides what it can disclose, to whom and for what purpose.

## Development status

On 31 December 2026, a single-host integration test verified delivery of one Query against the sender’s journal and the receiver’s stored receipt. The sender committed six records in one transaction. The application reader and a separate read-only SQLite query each matched **all six expected records byte for byte**.

The test verified issuance, not an answer to the Query. [Milestone report](docs/milestones/query-confirmation-and-readback.md) · [Implementation status](docs/implementation-status.md)

## Protocol overview

StrataDOME draws on second-order cybernetics by incorporating the relationships between observing systems, their observations and the assessments they collectively construct into the process of inference itself.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture/stratadome-end-to-end-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="docs/architecture/stratadome-end-to-end-light.jpg">
  <img alt="Four Participant Domains contribute Signals to an emergent Field. Relational Inference compares them with existing evidence. Validated transitions update Field Epistemic State (FES), and gaps can prompt bounded queries." src="docs/architecture/stratadome-end-to-end-light.jpg">
</picture>

*Figure 1. Four illustrative Domains contribute to an emergent Field. The red arrows trace the use of existing evidence, validated state changes and further inquiry.*

View full size: [Light](docs/architecture/stratadome-end-to-end-light.jpg) · [Dark](docs/architecture/stratadome-end-to-end-dark.jpg)

A **Domain** governs its protected records and local analysis. A **Cell** is an accountable participant within a Domain. It contributes **Signals** that identify the basis of a claim and the conditions on its use.

The system starts with no **Fields**. Creating a Field requires a recorded decision after all formation checks pass. The **Field Epistemic State (FES)** records what the evidence supports, what remains contested and what is unknown.

**[Relational Inference](docs/architecture.md#relational-inference)** compares new Signals with existing evidence. Two reports based on the same sensor reading may agree without providing independent confirmation. Only a validated, recorded transition can change the FES.

A **Query** requests information about a specific gap. The recipient may answer, withhold information or decline. A response requires evaluation before it can affect the assessment.

The **Lattice** is the network of relationships among Fields and Cells. Disclosure restrictions follow derived contributions across Fields.

## Computational sovereignty

The source Domain decides what it may disclose to a particular recipient for a particular purpose. The recipient decides whether to admit the contribution for evaluation. Neither decision gives the recipient broader rights to use or redistribute the information.

See [enforcement limits](docs/technical-overview.md#enforcement-limits) for what the runtime can control after disclosure.

## Documentation

| Document | Scope |
| --- | --- |
| [Architecture](docs/architecture.md) | Participants, evidence, Field formation and state changes |
| [Design principles](docs/principles.md) | Constraints on inference, disclosure and authority |
| [Technical overview](docs/technical-overview.md) | Runtime checks, storage boundaries and failure cases |
| [Implementation status](docs/implementation-status.md) | Implemented components and outstanding work |
| [Validation evidence](docs/validation.md) | Test conditions, observed results and limits |

This repository contains documentation. The reference implementation and its test inputs remain private.

## Rights and permissions

See [COPYRIGHT.md](COPYRIGHT.md).
