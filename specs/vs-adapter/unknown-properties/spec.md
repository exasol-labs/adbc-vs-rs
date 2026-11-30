# Feature: unknown_properties

Rejects a statement property that adbc-vs does not support, instead of ignoring it.

## Background

- `vs-adapter/virtual-schema-properties` owns the four supported properties: `DRIVER`, `CONNECTION_NAME`, `BUCKETFS_CONNECTION`, and `DRIVER_PATH`.
- An ignored property silently changes what a virtual schema exposes, for example a `SCHEMA_NAME` copied from the JDBC Virtual Schema, so an unknown property fails the statement.
- Exasol folds an unquoted property name to upper case and rejects a quoted one, so a name reaches the adapter in upper case.
- A property set to the empty string reads as absent throughout the adapter.

## Scenarios

### Scenario: Unknown property fails creation with a named error

* *GIVEN* a `CREATE VIRTUAL SCHEMA` statement setting `DRIVER`, `CONNECTION_NAME`, and also `SCHEMA_NAME` and `TABLE_FILTER`
* *WHEN* the adapter handles the request
* *THEN* the adapter MUST return an error
* *AND* the error message MUST name both `SCHEMA_NAME` and `TABLE_FILTER`
* *AND* the error message MUST list `DRIVER`, `CONNECTION_NAME`, `BUCKETFS_CONNECTION`, and `DRIVER_PATH` as the supported properties
* *AND* the adapter MUST return the error before it resolves any `CONNECTION`, so no source and no BucketFS endpoint is contacted

### Scenario: Unknown property names are matched as Exasol passes them

* *GIVEN* a `CREATE VIRTUAL SCHEMA` statement setting an unknown property `SCHEMA_NAME` and omitting `DRIVER`
* *WHEN* the adapter handles the request
* *THEN* the adapter MUST return the unknown-property error naming `SCHEMA_NAME`, because the unknown property is checked before a missing one
* *AND* a property name MUST match a supported one exactly as Exasol passes it, so an unquoted `driver` matches `DRIVER` because Exasol folds it to upper case
* *AND* an unknown property set to the empty string MUST read as absent and MUST NOT fail the statement

### Scenario: Unknown property fails setProperties

* *GIVEN* a virtual schema created with `DRIVER` and `CONNECTION_NAME`
* *WHEN* an `ALTER VIRTUAL SCHEMA ... SET` statement sets `SCHEMA_NAME`
* *THEN* the adapter MUST return the same unknown-property error as creation, naming `SCHEMA_NAME` and listing the supported properties
* *AND* the adapter MUST return the error before it resolves any `CONNECTION`
* *AND* the virtual schema MUST keep the properties and tables it had before the statement

### Scenario: An unknown property a schema already carries does not fail later requests

* *GIVEN* a virtual schema created by an earlier release whose properties include `SCHEMA_NAME`
* *WHEN* an `ALTER VIRTUAL SCHEMA ... SET` statement changes only supported properties
* *THEN* the adapter MUST NOT fail the statement for `SCHEMA_NAME`, because only the properties a statement sets are checked
* *AND* `refresh` MUST NOT fail for `SCHEMA_NAME`
