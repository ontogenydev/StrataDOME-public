# Architecture

StrataDOME regulates shared epistemic state across independently governed domains. The architecture couples distributed observation to inquiry: the result of one round of cognition determines which information is needed in the next. This feedback is mediated by the protocol rather than by a central controller with access to every participant's underlying state.

The following describes the intended architecture. The extent of its current implementation is documented separately in [implementation status](implementation-status.md).

## Participant Domains and Cells

A Participant Domain is an independently governed boundary within which source material, local inference and disclosure remain under local authority. A Cell is a recognized participant identity bound to such a domain, with an accountable role in the protocol. A sensor or model does not acquire Cell status merely because it generates information. These systems can contribute through the participant responsible for them.

Each participant determines the conditions under which information leaves its domain. A receiving participant is independently responsible for deciding whether the released contribution is admissible in its own context.

## Epistemic Signals

A Signal is an attributable epistemic act, rather than a raw data feed. It conveys a bounded representation of a contribution in a form that can be evaluated by another participant. Its origin and derivation must remain distinguishable from the mechanism that issued or transported it.

A Signal carries the context needed to interpret its content, including material uncertainty and the restrictions governing use. Its admission into a Field establishes its admissibility for evaluation; it does not establish the truth of its content.

## Emergent Fields

The protocol starts without Fields. A Field comes into existence only when live cross-context relationships satisfy the conditions for constitution. A predefined geographic region, institution or operational scenario can suggest a context for investigation, but cannot establish a Field by itself.

A Field maintains its own bounded Field Epistemic State (FES), which represents the current standing of propositions and hypotheses against the available evidence. Evidence relationships and dependence ancestry are represented separately so that the state can preserve unresolved alternatives. Gaps in that state provide the basis for further inquiry.

The constitution of a Field does not create a new sovereign authority. Its epistemic state need not be physically centralized, and it does not require possession of protected records to which it refers.

Fields also have a lifecycle. Their identity is maintained across justified changes in context; changes of sufficient significance can require a Field to narrow, widen, enter dormancy, split, merge or dissolve. These changes are attributable and must preserve the relevant history and constraints. A new identifier cannot be used to escape existing disclosure or inquiry obligations.

## Interferometric cognition

Interferometric cognition is the protocol's approach to evaluating relationships among contributions. A receiving epistemic method assesses a Signal against the proposition and context to which it relates. The transition mechanism evaluates the proposed result against the applicable constraints before recording a change in FES.

Consider two infrastructure operators reporting a disruption on the basis of the same upstream telemetry feed. The second report does not constitute a second independent observation. A measurement obtained through a genuinely separate source could change the evidential standing of the proposition, provided its context and relationship to the existing evidence are established. Where the dependency is unknown, independence cannot be presumed.

An epistemic transition can reinforce or contest a proposition, or abstain from modifying its standing. Contested interpretations can remain represented in the state. The decision to initiate further inquiry is distinct from the decision to modify that state.

Interferometric cognition describes this relational process rather than a fixed mathematical operator. The architecture accommodates different declared epistemic methods; the initial reference implementation takes a deterministic approach. The public documentation does not establish a general inference algorithm or calibrated measure of confidence. Recorded ancestry can reveal known dependence, but discovering concealed common sources or coordinated falsehoods requires further methods and evaluation.

## Recursive inquiry

The Query mechanism closes the epistemic feedback loop. A material gap in FES is qualified against a specific resolution criterion. The system can then identify a target from which discriminating information might be obtained and prepare a bounded request.

The recipient evaluates the request under its own sovereignty constraints. A returned contribution must pass receiving-side admission and evaluation before it can affect FES. The resulting state is examined against the original resolution criterion. If the gap remains material, further inquiry can follow within the inherited budget and disclosure constraints. An unresolved question is a valid outcome.

A previously established proposition is also subject to reevaluation. When its supporting evidence is corrected or loses current standing, known dependent propositions and derived contributions must be reconsidered. The predecessor remains in the historical record. This is a separate feedback mechanism from the pursuit of information through Queries.

## The Lattice

A Field can contribute a bounded representation of its epistemic state to another Field. Such a contribution retains its origin and material dependence ancestry. The receiving Field evaluates it under the same protocol that governs other Signals. A derived conclusion cannot acquire independent evidential weight merely by returning through another Field.

The recursive exchange of information among Fields and Cells gives rise to the Lattice. It is an emergent topology, not an epistemic subject or a higher authority. Relationships between Fields can support reasoning over broader contexts and direct new inquiries towards more localized sources. A broader context acquires no special authority by virtue of its scale.

A relationship between existing Fields does not automatically constitute a new Field. Nor does it combine the membership or disclosure rights of those Fields. Where a new persistent shared context is justified, it must satisfy its own constitution conditions.

## Operational boundary

StrataDOME can serve as the epistemic feedback layer of a wider cyber-physical or institutional system. Local sensing and control can operate independently of the protocol; external systems can contribute observations and make authorized use of its derived state.

The protocol regulates what can be established in a shared epistemic context and how that state is revised. It does not acquire the right to task a participant or actuate a system as a consequence of an inference. Any consequential operation must pass a separate authority pathway.
