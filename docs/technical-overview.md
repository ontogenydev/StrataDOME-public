# Technical overview

## Reference implementation

The reference implementation is written in Python. Protocol semantics and provenance are separate from transport and storage.

Local persistence uses SQLite. Sender state, delivery attempts and receiver records are tracked separately. Local integration tests use authenticated IPv4 loopback HTTP. Wide-area operation remains unverified by the published results.

## State transitions and epistemic methods

Field Epistemic State is bounded and versioned. Receiving methods evaluate admitted Signals against existing propositions and evidence. Methods do not write directly to Field state.

The transition mechanism checks inputs, source dependence and disclosure restrictions before recording an epistemic effect. Each transition retains its evidential basis and method. Abstention leaves belief state unchanged. Query generation is assessed separately.

The initial implementation takes a deterministic approach to support inspection and replay. The architecture permits other methods, including model-mediated evaluation. General inference accuracy and confidence calibration remain unverified.

## Query lifecycle and persistence

Query planning begins with a qualified gap in Field state. Preparation defines the request and its issuance constraints. Registration and delivery are tracked separately. Confirmation requires a durable receiver acknowledgement.

A receipt establishes acknowledgement, not acceptance or truth. Substantive responses require evaluation before they affect Field state.

The feedback loop reassesses the gap after a response. Subsequent Queries inherit applicable constraints and budgets. Current integration work focuses on the preparation-to-confirmation path.

## Sovereignty and governed crossing

Source domains evaluate and enforce their disclosure conditions. Recipients independently decide whether to accept contributions. Acceptance does not expand the original release.

Authorization is specific to the protected object, recipient, purpose and current context. Prior access or Field membership is insufficient to authorize a different use. Derived contributions must retain applicable restrictions and provenance.

Enforcement applies to operations within participating runtimes. Information copied outside that boundary is no longer subject to direct runtime enforcement. Authentication and integrity checks do not establish the truth of evidence.

## Cumulative disclosure and Query confidentiality

Retaining source records does not prevent indirect disclosure. Related releases and Queries must be assessed together against the recipient's purpose and known information.

Query content and metadata also present disclosure risks. Resistance to traffic analysis and arbitrary reconstruction has not been demonstrated. No quantitative privacy guarantee has been established.

## Correction and recursive dependence

Corrections and retractions preserve the original record. Known dependent claims require reevaluation. Revoking permission to rely on a contribution does not establish its falsity.

Derived Signals retain their evidence ancestry across Fields. Repeated circulation of the same evidence does not create independent support.

Complete correction propagation under network partition or malicious suppression remains unverified.

## Adversarial scope

Adversarial evaluation must account for false information and concealed source dependence, including from authorized participants. The protocol is designed to preserve contested evidence and unresolved interpretations.

Resistance to coordinated deception, inference poisoning and disclosure probing requires further security evaluation. The published tests establish no general robustness guarantee.

## Related research

[Dong, Berti-Equille and Srivastava](https://www.vldb.org/pvldb/vol2/vldb09-pvldb47.pdf) examine source dependence in truth discovery. [Federated analytics](https://research.google/blog/federated-analytics-collaborative-data-science-without-data-collection/) addresses computation over locally held data. [Secure multiparty computation](https://csrc.nist.gov/Projects/pec) addresses joint computation under cryptographic security assumptions. [International Data Spaces](https://internationaldataspaces.org/wp-content/uploads/IDS-Reference-Architecture-Model-3.0-2019.pdf) addresses controlled exchange and data sovereignty.

StrataDOME combines governed epistemic exchange with persistent shared state and recursive inquiry. The research focuses on this integration, not the novelty of each constituent technique.

No performance advantage over conventional federation or equivalence to MPC security guarantees has been demonstrated.

## Publication status

The implementation and full protocol specification are not published here.
