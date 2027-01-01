# Verified query delivery and six-record readback

**Engineering milestone · 31 December 2026**

StrataDOME sent one Query and verified the receiver’s durable receipt against the sender’s journal. The sender committed six records in a single SQLite transaction and returned `ISSUED`. Before the session closed, **both read paths matched all six expected records**, including the updated Field Epistemic State.

Issuance confirms delivery. It does not establish an answer, resolve the information gap or authorize action.

## What counted as success

All four checks refer to the same Query and delivery.

| Check | Observed result |
| --- | --- |
| Delivery | After the authenticated loopback HTTP listener closed, the application read the sender’s journal and the receiver’s durable receipt. Both matched the transmission. |
| Confirmation and commit | The application validated the evidence, current authorization and disclosure restrictions. The sender committed the six records together and acknowledged their references in the expected order. |
| Application readback | The application reader checked the publication owner and prerequisite history, then returned all six records. |
| Independent storage readback | A separate read-only SQLite connection retrieved the same six records without using the application reader. |

Each read had to match the expected publication, not just the other read. For each position, the test compared the record reference, revision, integrity digest and complete canonical bytes.

## The six records in publication order

| Order | Record | Revision | What it records |
| ---: | --- | ---: | --- |
| 1 | Disclosure constraints | 1 | Restrictions that still apply to the confirmation outputs |
| 2 | Method result | 1 | The result of evaluating the confirmation evidence |
| 3 | Epistemic transition | 1 | The attributable change to shared state |
| 4 | Field | 5 | The link to the updated shared assessment |
| 5 | Field Epistemic State | 5 | The resulting assessment, distinct from the Field itself |
| 6 | Query lifecycle | 3 | The progression from creation and planning to issuance |

## What the result establishes

**Atomicity covered the six sender-side records only.** The network exchange and the receiver’s write were not part of that transaction. The independent read used a different code path to inspect the same database. It was neither a replica check nor a third-party audit.

The run used four distinct test Domain roles, two transport endpoints and separate local databases in one isolated worker on one host. It did not demonstrate isolation between independently operated organizations, multi-host operation, crash recovery, repeatability or throughput.

The result applies to one frozen development build. It does not establish full protocol conformance or production readiness.

[Protocol diagram](../../README.md#protocol-overview) · [Transaction boundary](../technical-overview.md#transaction-boundary) · [Validation evidence](../validation.md)
