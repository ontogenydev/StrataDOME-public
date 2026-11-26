# Validation evidence

## Validation snapshot: 2026-10-03

**Implementation commit:** `19f318597337864c805a949287e5ba11485ed13a`  
**Timezone:** UTC-05:00  
**Working tree:** clean at validation start and after the focused run  
**Host environment:** Microsoft Windows NT 10.0.26200.0  
**Python:** 3.14.6

The pytest version was not separately recorded. The commands and sanitized output are preserved in [validation-log-2026-10-03.txt](validation-log-2026-10-03.txt).

## Specification and traceability checks

The specification and traceability validator reported:

- 10 of 10 checks passed
- 0 errors
- 0 warnings
- 1 notice: a registered extraction-package archive was absent from the repository

The result establishes passage of the registered checks at this revision. It does not independently establish the correctness of the specification or conformance with all of its requirements.

## Focused implementation tests

The selected test files exercise record bindings, Query lifecycle records and delivery-interface contracts.

- 81 tests passed
- 0 failures
- Reported execution time: 17.22 seconds

This is the duration of the selected test run, not a protocol latency or throughput benchmark. The tests do not establish successful operation of the complete cross-domain lifecycle.

## Commands executed

```text
python -B -m tools.spec_check --root .

python -B -m pytest -q -p no:cacheprovider \
  tests/implementation/test_query_record_bindings.py \
  tests/implementation/test_query_cycle_records.py \
  tests/implementation/test_query_delivery_ports.py
```

## Scope of the record

This snapshot is project-reported evidence for the recorded implementation revision. The reference implementation and selected tests are not available in this public repository, so readers cannot independently reproduce the run from the published materials.

A verified complete cross-node lifecycle and repeatability remain outstanding. The published record contains no measured assessment of inference accuracy, uncertainty calibration, cumulative leakage or resistance to coordinated manipulation. Independent evaluation has not been reported here.

See [implementation status](implementation-status.md) for the current integration objective.
