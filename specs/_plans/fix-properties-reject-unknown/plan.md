# Plan: fix-properties-reject-unknown

## Summary

`createVirtualSchema` and `setProperties` reject every property other than `DRIVER`, `CONNECTION_NAME`, `BUCKETFS_CONNECTION`, and `DRIVER_PATH`, with an error that names each unknown property and lists the supported ones. A definition copied from the JDBC Virtual Schema then fails instead of exposing the wrong tables.

## Context

- Issue: https://github.com/exasol-labs/adbc-vs-rs/issues/15
- `create_schema::read_properties` returns every property the request carries, and the handlers read only the four they know. A statement with `SCHEMA_NAME='finance'` succeeds and exposes the tables of the address's own namespace.
- The PostgreSQL JDBC Virtual Schema rejects unknown properties (`E-VSCJDBC-13`), so users migrating from it expect the same.
- A `setProperties` request carries the schema's current properties under `schemaMetadataInfo.properties` and the changed ones under top-level `properties`. Only the top-level ones are new.
- A schema created by an earlier release may already carry an unknown property. `refresh` and a `setProperties` that does not set one must keep working for it.

## Features

| Feature | Status | Spec |
|---------|--------|------|
| vs-adapter/virtual-schema-properties | CHANGED | `vs-adapter/virtual-schema-properties/spec.md` |

## Impact

- **Behavior change:** a `CREATE VIRTUAL SCHEMA` or `ALTER VIRTUAL SCHEMA ... SET` statement that sets a property adbc-vs does not support now fails. Before, it succeeded and the property was ignored.
- Existing virtual schemas keep working: `refresh` and a `SET` of supported properties do not check properties the schema already carries.
- `docs/create-virtual-schema.md` states that other properties are rejected.
- Version: patch bump, `0.10.1` to `0.10.2`.

## Requirements

| Requirement | Details |
|-------------|---------|
| Supported set | One constant list in `create_schema.rs`, built from the existing property-name constants, used by both the check and the error text |
| Check placement | `create_virtual_schema` checks `schemaMetadataInfo.properties`; `set_properties` checks the non-null top-level `properties`. Both run before `discover`. `refresh` runs no check |
| Error | New `SchemaError::UnknownProperties(Vec<String>)`, names sorted, message lists every unknown name and the supported set |
| Empty value | An unknown property whose value is the empty string is skipped, as `optional_property` already skips empty values |

## Dead Code Removal

| Type | Location | Reason |
|------|----------|--------|
| None | | The check adds a step; no existing code becomes redundant |

## Verification

### Scenario Coverage

| Scenario | Test Type | Test Location | Test Name |
|----------|-----------|---------------|-----------|
| Unknown property fails creation with a named error | Integration (dispatch, no Docker) | `crates/adbc-vs-adapter/tests/dispatch_test.rs` | `unknown_property_fails_create_before_any_connection` |
| Unknown property names are matched as Exasol passes them | E2E (real Exasol key folding) | `crates/adbc-vs-adapter/tests/e2e_postgres_test.rs` | `unknown_property_fails_create_and_set_properties` |
| Unknown property fails setProperties | E2E | `crates/adbc-vs-adapter/tests/e2e_postgres_test.rs` | `unknown_property_fails_create_and_set_properties` |
| An unknown property a schema already carries does not fail later requests | Integration (dispatch, no Docker) | `crates/adbc-vs-adapter/tests/dispatch_test.rs` | `recorded_unknown_property_fails_no_later_request` |

The dispatch tests use `FakeCtx` with no `CONNECTION` registered: an unknown-property error proves the check ran before any connection was resolved. `unknown_property_fails_create_before_any_connection` also covers the missing-`DRIVER` precedence and the empty-value case. `recorded_unknown_property_fails_no_later_request` sends a `refresh` and a `setProperties` whose `schemaMetadataInfo.properties` carries `SCHEMA_NAME` and asserts each fails for a reason other than an unknown property. The earlier-release case cannot be built in E2E without an older release, so the dispatch tier covers it. The E2E test runs `CREATE VIRTUAL SCHEMA ... WITH DRIVER='postgresql' CONNECTION_NAME=... schema_name='finance'` (unquoted, lower case) and asserts the error names `SCHEMA_NAME`, then runs `ALTER VIRTUAL SCHEMA <existing> SET SCHEMA_NAME='finance'` and asserts the same error and that the schema's tables are unchanged.

### Manual Testing

| Feature | Command | Expected Output |
|---------|---------|-----------------|
| vs-adapter/virtual-schema-properties | `exapump sql "CREATE VIRTUAL SCHEMA PG_BAD USING ADBC_VS.ADBC_ADAPTER WITH DRIVER='postgresql' CONNECTION_NAME='PG_CONN' SCHEMA_NAME='finance' TABLE_FILTER='t'"` against the `make stack-up-exasol stack-up-postgres` stack | Statement fails; message names `SCHEMA_NAME` and `TABLE_FILTER` and lists `DRIVER`, `CONNECTION_NAME`, `BUCKETFS_CONNECTION`, `DRIVER_PATH` |

### Checklist

| Step | Command | Expected |
|------|---------|----------|
| Build | `make cross-udf-build` | Exit 0 |
| Test | `make test` | 0 failures |
| E2E | `make test-e2e-postgres` | 0 failures |
| Lint | `make lint` | 0 warnings |
| Format | `make fmt-check` | No changes |
