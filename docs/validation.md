# Validation evidence

| Date | Scope | Result |
| --- | --- | --- |
| [31 December 2026](#query-issuance-and-readback) | One integration run on a frozen development build | One confirmed Query issuance. Two read paths each matched all six committed records. |
| [3 October 2026](#validation-snapshot-2026-10-03) | Focused tests on an earlier implementation revision | 81 tests passed. All 10 specification and traceability checks passed with one notice. |

## Query issuance and readback

**31 December 2026.** Four test Domain roles used two authenticated loopback endpoints and separate local databases in one isolated worker on one host.

The test required four checks for the same Query:

1. **Delivery:** the returned receipt had to agree with the sender’s journal and the receiver’s stored receipt. The application checked both stores after the listener closed.
2. **Confirmation:** the sender had to commit all six records together, acknowledge them in order and return `ISSUED`.
3. **Application readback:** the reader had to verify the publication owner and prerequisite history, then return all six expected records in order.
4. **Independent storage readback:** a separate read-only SQLite query had to retrieve the same publication without calling the application reader.

All four checks passed. Before the session closed, each read matched every expected record by position, reference, revision, digest and complete canonical bytes. The [milestone report](milestones/query-confirmation-and-readback.md#the-six-records-in-publication-order) lists the records and observed revisions.

The second read was independent of the application reader. It used the same database, in the same worker, during the same session. It was not a replica comparison, a restart test or an external audit. The transaction covered only the six sender records.

## Validation snapshot: 2026-10-03

These results apply only to the revision below. The December integration test used a different build.

| Item | Recorded value |
| --- | --- |
| Implementation commit | `19f318597337864c805a949287e5ba11485ed13a` |
| Environment | Microsoft Windows NT 10.0.26200.0 · Python 3.14.6 · UTC−05:00 |
| Working tree | Clean before and after the focused run |
| Test runner | pytest, version not recorded |

### Specification and traceability checks

All 10 checks passed with zero errors, zero warnings and one notice. The extraction archive was absent from the repository, so the validator could not recheck its registered digest against a local copy. These checks cover specification integrity and traceability, not runtime conformance.

### Focused implementation tests

All 81 selected tests passed in 17.22 seconds. They covered record bindings, Query lifecycle records and delivery interfaces. The duration measures the test suite, not Query latency.

The [original validation log](validation-log-2026-10-03.txt) contains the commands, selected test files, output and scope note.

## Evidence limits

This repository contains documentation and the October test log. The implementation, test inputs and underlying integration records are private. Neither result is independently reproducible from this repository alone.

See [implementation status](implementation-status.md#what-remains-to-be-established) for the remaining evaluation work.
