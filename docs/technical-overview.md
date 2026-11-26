# Technical overview

## Reference implementation

The current reference implementation is written in Python. Protocol semantics and provenance are separated from infrastructure adapters. Runtime composition binds concrete services to those interfaces without giving the transport or storage layer authority over epistemic state.

Local persistence uses SQLite. Sender lifecycle state, delivery-attempt records and the durable receiver record have distinct roles. Authenticated IPv4 loopback HTTP is the reference transport used for local integration work. It is not a requirement of the architecture or evidence of wide-area deployment.

## State transitions and epistemic methods

The architecture represents Field Epistemic State as a versioned, bounded body of shared cognition. An admitted Signal is evaluated in the context of the receiving Field. The declared epistemic method proposes a relation to the proposition under examination; it does not write the Field's state directly.

The receiving transition mechanism is responsible for validating the input and the resulting epistemic effect, including relevant dependence and disclosure constraints. A transition records its basis and the method through which it was obtained. Abstention leaves the proposition's belief state unchanged but can still provide a basis for a Query.

The initial implementation uses a deterministic method boundary. This provides a tractable basis for inspecting transitions and replaying their recorded lineage. The design permits additional methods, including model-mediated evaluation, within that boundary. No universal confidence calculus or general inference-accuracy claim follows from this arrangement.

## Query lifecycle and persistence

Query planning begins from a qualified gap in Field state. Preparation determines the bounded request and the conditions governing its issuance. Delivery is tracked separately from registration, and the receiving side must persist its acknowledgement before the lifecycle proceeds to the relevant confirmation stage.

A delivery receipt records what the receiving endpoint acknowledged. It does not establish the admissibility or truth of a substantive response. Incorporating that response into shared state requires epistemic evaluation and an attributable transition.

The longer-term feedback mechanism links response admission to reevaluation of the gap. Further Queries must inherit the relevant constraints and acquisition budgets. The current integration objective concerns the governed preparation-to-confirmation path; it is not a completed demonstration of unrestricted recursive cognition.

## Sovereignty and governed crossing

The source-side boundary separates declarative disclosure conditions from their evaluation and enforcement. A source-local sovereignty resolver determines the applicable disposition, which a Gateway enforces when a contribution crosses the domain boundary. The recipient then evaluates acceptance under its own rules. Receipt cannot broaden the source's release.

Protected use requires an authorization appropriate to the particular object, recipient, purpose and current context. A previous release or Field membership is not sufficient to authorize a different use. Derivation must preserve sufficient lineage and effective restrictions for downstream operations to be evaluated.

The architecture governs operations mediated by participating runtimes. It cannot enforce the future conduct of a recipient that has copied information outside that boundary. Authentication and integrity checks establish properties of the exchange, not the factual reliability of the material exchanged. Deployment assurance therefore depends on the enforcing runtime and the validity of its policy inputs, among other trust assumptions.

## Cumulative disclosure and Query confidentiality

A domain can retain its source records and still disclose sensitive information indirectly. An individually permissible answer can become revealing when combined with previous releases or information already known to the recipient. The design requires cumulative disclosure evaluation against the available recipient and purpose context, including related Queries. It cannot assume visibility into everything a recipient knows.

The request itself can expose information about the sender. Query content and metadata must therefore be considered within the disclosure boundary. The published results do not establish resistance to traffic analysis or arbitrary reconstruction, and no quantitative privacy guarantee has been demonstrated.

## Correction and recursive dependence

A correction or retraction creates a successor record rather than rewriting the issued predecessor. Known dependent claims must be reevaluated against the change in evidential standing. Revision of a disclosure authorization is a distinct event: withdrawal of the right to rely on an object does not establish the falsity of its content.

Field-derived Signals retain their material evidence ancestry across crossings. This is necessary because a contribution can recur within the Lattice through several distinct paths. If the same underlying evidence returns to a Field in derived form, its circulation must not be mistaken for an independent source of support.

The intended correction mechanism is bounded by known lineage and reachable participants. The public validation does not demonstrate complete correction propagation under network partition or malicious suppression.

## Adversarial scope

The protocol must address the possibility that an authorized participant contributes misleading information or conceals its dependence on another source. Valid authentication does not make such a contribution reliable. The design preserves the ability to contest evidence and represent unresolved standing, with the treatment of suspected manipulation governed by the applicable rules.

Resistance to coordinated deception, inference poisoning and disclosure probing remains a matter for explicit threat modelling and adversarial evaluation. No security proof or general robustness guarantee is established by the published tests.

## Relationship to established work

StrataDOME draws on problems with substantial prior art. [Dong, Berti-Equille and Srivastava](https://www.vldb.org/pvldb/vol2/vldb09-pvldb47.pdf) examine source dependence in truth discovery. [Federated analytics](https://research.google/blog/federated-analytics-collaborative-data-science-without-data-collection/) addresses computation over locally held data. [Secure multiparty computation](https://csrc.nist.gov/Projects/pec) provides cryptographic approaches to joint computation under specified security assumptions. [International Data Spaces](https://internationaldataspaces.org/wp-content/uploads/IDS-Reference-Architecture-Model-3.0-2019.pdf) addresses controlled data exchange and data sovereignty.

StrataDOME's architectural focus is the coupling of governed epistemic exchange to persistent shared state and recursively directed inquiry across independently governed domains. The feedback mechanism is intended to operate across Field relationships while retaining the origin and restrictions of the contributing evidence. This integration is the subject of the research; it is not a claim that the constituent techniques are individually new.

Comparative performance and assurance remain empirical questions. No equivalence to secure multiparty computation or general advantage over conventional federation has been demonstrated.

## Public specification boundary

This repository explains the architecture and selected implementation mechanisms. The normative schemas, complete state-transition rules and executable inference methods have not been published. An independent interoperable implementation or full conformance assessment cannot yet be derived from this material alone.
