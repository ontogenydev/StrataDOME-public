# Validation evidence

## Validation snapshot: 2026-10-03

**Implementation commit:** `19f318597337864c805a949287e5ba11485ed13a`  
**Timezone:** UTC-05:00  
**Working tree:** clean before and after the focused run  
**Host environment:** Microsoft Windows NT 10.0.26200.0  
**Python:** 3.14.6

The pytest version was not recorded. See the [validation log](validation-log-2026-10-03.txt) for commands and sanitized output.

## Specification and traceability checks

- 10 of 10 checks passed
- 0 errors
- 0 warnings
- 1 notice: a registered extraction-package archive was absent from the repository

These checks do not verify full protocol conformance.

## Focused implementation tests

The tests cover record bindings, Query lifecycle records and delivery interfaces.

- 81 tests passed
- 0 failures
- Execution time: 17.22 seconds

The reported duration is for the selected test suite. It is not a protocol performance benchmark.

## Commands executed

```text
python -B -m tools.spec_check --root .

python -B -m pytest -q -p no:cacheprovider \
  tests/implementation/test_query_record_bindings.py \
  tests/implementation/test_query_cycle_records.py \
  tests/implementation/test_query_delivery_ports.py
```

## Scope

These results apply to the recorded revision and selected tests. The implementation and tests are private, so the run is not independently reproducible from this repository.

The complete cross-domain lifecycle remains unverified. This snapshot contains no benchmarks for inference accuracy, uncertainty calibration, cumulative leakage or resistance to coordinated manipulation. It reports no independent evaluation.

See [implementation status](implementation-status.md) for current progress.
