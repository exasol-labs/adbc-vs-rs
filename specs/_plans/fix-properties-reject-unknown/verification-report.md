# Verification Report: fix-properties-reject-unknown

## Verdict

| Result | Details |
|--------|---------|
| **PASS** | `createVirtualSchema` and `setProperties` reject unknown properties before any `CONNECTION` is resolved; all suites green |
| Code review | 0 findings — 0 fixed |

| Check | Status |
|-------|--------|
| Build | ✓ |
| Tests | ✓ |
| Lint | ✓ |
| Format | ✓ |
| Scenario Coverage | ✓ |
| Manual Tests | ✓ |

## Test Evidence

### Coverage

| Type | Coverage % |
|------|------------|
| Unit | not measured |
| Integration | not measured |

### Test Results

| Type | Run | Passed | Ignored |
|------|-----|--------|---------|
| Unit (`make test`, includes `dispatch_test.rs`) | 885 | 885 | 0 |
| Integration (`make test-e2e-postgres`, Exasol Docker) | 288 | 288 | 0 |

### Manual Tests

| Test | Result |
|------|--------|
| `exapump sql "CREATE VIRTUAL SCHEMA PG_BAD USING ADBC_VS.ADBC_ADAPTER WITH DRIVER='postgresql' CONNECTION_NAME='ADBC_VS_POSTGRES' DRIVER_PATH='…/libadbc_driver_postgresql.so' SCHEMA_NAME='finance' TABLE_FILTER='t'"`: fails with `the statement sets unsupported properties SCHEMA_NAME, TABLE_FILTER; adbc-vs supports only DRIVER, CONNECTION_NAME, BUCKETFS_CONNECTION, DRIVER_PATH`; `PG_BAD` absent from `SYS.EXA_ALL_VIRTUAL_SCHEMAS` | ✓ |

## Tool Evidence

### Linter

```
make lint: exit 0, both clippy runs (-D warnings) finished with no warnings
```

### Formatter

```
make fmt-check: exit 0, no changes
```

## Scenario Coverage

| Domain | Feature | Scenario | Test Location | Test Name | Passes |
|--------|---------|----------|---------------|-----------|--------|
| vs-adapter | virtual-schema-properties | Unknown property fails creation with a named error | `crates/adbc-vs-adapter/tests/dispatch_test.rs` | `unknown_property_fails_create_before_any_connection` | Pass |
| vs-adapter | virtual-schema-properties | Unknown property names are matched as Exasol passes them | `crates/adbc-vs-adapter/tests/e2e_postgres_test.rs`, `dispatch_test.rs` | `unknown_property_fails_create_and_set_properties`, `unknown_property_fails_create_before_any_connection` | Pass |
| vs-adapter | virtual-schema-properties | Unknown property fails setProperties | `crates/adbc-vs-adapter/tests/dispatch_test.rs`, `e2e_postgres_test.rs` | `unknown_property_fails_set_properties_before_any_connection`, `unknown_property_fails_create_and_set_properties` | Pass |
| vs-adapter | virtual-schema-properties | An unknown property a schema already carries does not fail later requests | `crates/adbc-vs-adapter/tests/dispatch_test.rs` | `recorded_unknown_property_fails_no_later_request` | Pass |

## Notes

- Three plan-review findings were folded into the tests: the error echoes no property value (asserted in both tiers), a dispatch test proves `setProperties` fails before any `CONNECTION`, and the E2E test asserts the failed `ALTER` records no `SCHEMA_NAME` property.
- The first E2E run failed on a test defect: the harness error repeats the SQL text, which holds the value. The value assertion now reads only the adapter's message.
- MySQL and Trino E2E suites were not run: the check runs before any driver-specific code.
