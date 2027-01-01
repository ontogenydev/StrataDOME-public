# Architecture

StrataDOME draws on second-order cybernetics by incorporating the relationships between observing systems, their observations and the assessments they collectively construct into the process of inference itself.

StrataDOME separates three decisions: what a source may disclose, how a recipient evaluates the contribution and whether that evaluation warrants a change to shared state. Operational decisions remain outside the protocol.

This page describes the design. [Implementation status](implementation-status.md) identifies what the reference runtime has demonstrated.

## Participant Domains and Cells

A **Participant Domain** controls its protected records, local terminology, analysis and disclosure policy. A **Cell** is an accountable participant identity bound to a Domain. A sensor can supply a reading and a model can interpret it. Neither acquires the authority of a Cell by producing information.

The source Domain decides whether to release a contribution under specific conditions. The recipient makes a separate admission decision. Admission permits evaluation without establishing the truth of the contribution.

## Epistemic Signals

An **Epistemic Signal** is an attributable contribution for a defined use. It carries information about its origin, derivation, context, uncertainty and disclosure restrictions. The source can contribute a result without disclosing every record used to produce it.

## Emergent Fields

The system starts with **no Fields**. A topic, location or administrative category cannot create or reserve one. A Field requires a single attributable record that passes every constitution check and records an explicit decision to create the Field.

The Field’s identity is distinct from its **Field Epistemic State (FES)**. The FES records the current standing of propositions and hypotheses, their supporting and conflicting evidence, and unresolved alternatives. It can change without changing the identity of the Field.

## Relational Inference

Relational Inference evaluates how an admitted Signal relates to existing claims and evidence. The receiving method considers agreement, contradiction and source dependence separately.

Consider two operators who report the same disruption:

- If both reports derive from the same sensor reading, the second report adds no independent observation.
- If the relationship between their sources is unknown, independence remains unestablished.
- If the reports conflict, the Field can retain both interpretations and record the disagreement.

The initial implementation uses a deterministic method. The protocol does not prescribe a single mathematical operator. A method proposes an evaluation; only the transition mechanism can validate and record a change to the FES.

A transition can reinforce a claim, contest it or abstain. Abstention leaves belief unchanged. Whether a gap warrants a Query is a separate decision.

## Recursive inquiry

A **Query** specifies what information is missing, which source to ask and what limits apply. A request may end without an answer. If the source responds, the requester evaluates the contribution against the original gap. Inquiry stops when the gap is resolved, no remaining source can add relevant evidence or a limit is reached.

If an operator corrects the original reading, both reports may need review. The protocol preserves the earlier records and requires reevaluation of known dependent conclusions.

## The Lattice

The **Lattice** consists of relationships among Fields and Cells. A Field may exchange a derived Signal with another Field when the applicable disclosure conditions permit it. The receiving Field evaluates that Signal in its own context. Circulation does not make the evidence independent or transfer disclosure authority.

A connection between Fields neither combines their membership nor constitutes a new Field. The Lattice has no shared assessment or governing authority of its own.

[Protocol diagram](../README.md#protocol-overview) · [Design principles](principles.md) · [Technical overview](technical-overview.md)
