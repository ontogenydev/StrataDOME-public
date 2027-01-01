# Technical overview

The Python reference implementation separates protocol decisions from storage and transport. The [single-host integration test](milestones/query-confirmation-and-readback.md) used SQLite for persistence and authenticated HTTP over IPv4 loopback for delivery. These are implementation choices, not protocol requirements.

## State transitions and epistemic methods

The receiving runtime checks the origin, scope, validity and disclosure conditions of each Signal. It evaluates source dependence before assigning independent weight to evidence.

[Relational Inference](architecture.md#relational-inference) uses a declared method to assess a Signal against a claim and its existing evidence. The method proposes a result. The transition mechanism checks the result and records the evidential basis, the method used and the resulting version of the Field Epistemic State (FES).

Two decisions remain separate:

- **Effect on a claim.** The evidence may reinforce or contest the claim. The method may also abstain, leaving belief unchanged.
- **Need for inquiry.** An unresolved gap may justify a Query even when the method abstains.

The initial method is deterministic. A method failure is an error, not an abstention. It cannot authorize a state change.

## Query lifecycle and persistence

The sender prepares a Query for a defined gap, recipient and purpose. Preparation fixes the constraints on issuance. The runtime keeps the following records separate:

| Record | Writer | What it establishes |
| --- | --- | --- |
| Delivery journal | Sender | Which delivery the sender initiated and what it observed |
| Inbox receipt | Receiver | Which delivery the receiver recorded |
| Confirmation records | Sender | Which state changes the sender committed after validating the delivery evidence |

In the integration test, the application verified that the sender’s journal, the returned receipt and the receiver’s stored receipt referred to the same delivery. Confirmation also checks current authorization, prerequisite records and disclosure restrictions. A successful HTTP response alone does not satisfy these checks.

The sender commits the [six confirmation records](milestones/query-confirmation-and-readback.md#the-six-records-in-publication-order) in one local transaction. The runtime compares the acknowledgment with the expected sequence of record references. The resulting Query state is `ISSUED`.

### Transaction boundary

The receiver can retain a receipt even if the sender has not completed confirmation. An interruption between those writes leaves separate questions: did the receiver record the delivery, and did the sender commit its state change? Evidence of either write alone cannot establish the other.

### Readback in the integration test

The application reader checked the publication owner and prerequisite history. A separate read-only SQLite query retrieved the same records in stored order without using that reader. The test compared each result with the expected publication by reference, revision, digest and full canonical bytes. Canonical bytes are the exact serialized representation of a record.

Both reads ran before the session closed. They tested retrieval of the committed records, not recovery after a restart. The [validation record](validation.md#query-issuance-and-readback) describes the test conditions.

## Enforcement limits

A source Domain decides whether a particular object may cross a boundary. Its decision depends on the recipient, purpose, scope, level of detail, validity period and permitted downstream use. Field membership and prior access do not authorize a new use.

The receiving Domain separately evaluates whether to admit the contribution. Restrictions continue to apply to derived information. Once information leaves a participating runtime, that runtime cannot directly control copies held elsewhere.

### Cumulative disclosure and Query confidentiality

A series of individually permitted releases can reveal more than any one release. The runtime must consider what the recipient could infer from related releases and known context. The contents and timing of a Query may themselves reveal information about the requester.

The available tests do not establish a quantitative privacy bound or resistance to traffic analysis, reconstruction or disclosure probing.

### Corrections and source dependence

Corrections and retractions preserve the original record. Known dependent claims require reevaluation. Revoking permission to use evidence does not establish that the evidence was false.

An authenticated source can still supply false information or conceal a common source. The tests do not establish resistance to coordinated deception or complete propagation of corrections during a network partition.

## Related research

- [Integrating Conflicting Data: The Role of Source Dependence — Dong, Berti-Equille and Srivastava](https://www.vldb.org/pvldb/vol2/vldb09-pvldb47.pdf)
- [Federated analytics — Google Research](https://research.google/blog/federated-analytics-collaborative-data-science-without-data-collection/)
- [Privacy-enhancing cryptography — NIST](https://csrc.nist.gov/Projects/pec)
- [Reference Architecture Model 3.0 — International Data Spaces Association](https://internationaldataspaces.org/wp-content/uploads/IDS-Reference-Architecture-Model-3.0-2019.pdf)

These references provide context. The reported tests include no comparative performance study or demonstration of cryptographic privacy guarantees.
