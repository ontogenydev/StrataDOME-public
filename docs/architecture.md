# Architecture

StrataDOME is designed to regulate shared epistemic state across independently governed domains. Distributed observations inform shared conclusions, which in turn guide further inquiry. The protocol does not require a central controller with access to protected source state.

This document describes the intended architecture. See [implementation status](implementation-status.md) for current progress.

## Participant Domains and Cells

A Participant Domain governs its own source state, local inference and disclosure. A Cell is an accountable participant identity bound to a domain. Sensors and models contribute through accountable participants; producing information does not confer Cell status.

The source domain decides what to disclose. The recipient independently evaluates whether to accept a contribution.

## Epistemic Signals

A Signal is an attributable epistemic act. It represents a contribution for evaluation by another participant rather than exposing a raw data feed.

Signals retain their origin, derivation, context, uncertainty and applicable disclosure restrictions. Admission permits evaluation without establishing truth.

## Emergent Fields

A Field forms when live relationships across domains meet the conditions for constitution. A predefined topic, geography or operational scenario is insufficient on its own.

Field Epistemic State (FES) records the standing of propositions and hypotheses against available evidence. It tracks evidence and source dependence separately and preserves unresolved alternatives. Gaps in FES guide further inquiry.

A Field does not require centralized storage or possession of protected source records. Its boundaries evolve with its context. Lifecycle changes must preserve the relevant history and constraints.

## Interferometric cognition

Interferometric cognition evaluates relationships among contributions. Receiving methods assess Signals in context; the transition mechanism validates and records changes to FES.

Two infrastructure operators reporting a disruption from the same telemetry feed do not provide two independent observations. Unknown source dependence does not establish independence.

Epistemic transitions distinguish reinforcement, contestation and abstention. Contested interpretations remain represented where warranted. Changes to belief and the need for further inquiry are assessed separately.

The protocol supports different epistemic methods. Interferometric cognition does not designate a fixed mathematical operator. The initial implementation uses a deterministic approach. Detection of concealed common sources and coordinated falsehoods requires further evaluation.

## Recursive inquiry

Queries close the feedback loop. A qualified gap in FES guides the selection of a source and the preparation of a bounded request.

The responding domain determines what to disclose. Returned contributions undergo evaluation before any change to FES. The Field then reassesses the original gap. Further inquiry remains subject to disclosure constraints, resource limits and stopping conditions. Unresolved gaps are valid outcomes.

Previously established conclusions require reevaluation when their supporting evidence is corrected or loses validity. The historical record is retained.

## The Lattice

Fields exchange bounded representations of epistemic state. Derived contributions retain their origin and source dependence. The receiving Field evaluates them under the same protocol as other Signals. Repeated circulation does not confer independent evidential weight.

The Lattice emerges from relationships among Fields and Cells. It supports reasoning across contexts and scales without owning a shared epistemic state of its own. The protocol does not require a complete view of the Lattice or a higher authority.

Relationships between Fields do not combine their membership or disclosure rights. A new Field requires its own constitution.

## Operational boundary

StrataDOME is designed to function as an epistemic feedback layer within wider institutional and cyber-physical systems. Local sensing and control remain distinct from protocol-level cognition.

The protocol governs the formation and revision of shared knowledge. Tasking, control and actuation require separate authorization.
