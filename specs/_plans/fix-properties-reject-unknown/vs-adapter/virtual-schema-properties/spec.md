# Feature: virtual_schema_properties

Validates the properties of a `CREATE VIRTUAL SCHEMA` statement and selects the route that provisions the source's ADBC driver.

## Background

- `vs-adapter/create-virtual-schema` owns the table discovery, the source qualifier, identifier case, `adapterNotes`, and source preconditions that follow once the properties are accepted.
- The statement takes two required properties — `DRIVER` and `CONNECTION_NAME` — and two optional ones, `BUCKETFS_CONNECTION` and `DRIVER_PATH`. `vs-adapter/driver-selection` owns the accepted `DRIVER` set, the case-insensitive match, and the error that names every accepted value. The property is `CONNECTION_NAME` rather than `CONNECTION` because Exasol's parser reserves `CONNECTION` inside a `WITH` clause and rejects a quoted property name, so a virtual schema carrying that property name can never be created.
- `DRIVER_PATH` names a BucketFS path holding the ADBC driver shared library for the named driver. When it is set, the adapter uses exactly that file and skips driver self-install entirely, per `driver-provisioning/driver-self-install`. It applies to every driver technology rather than to one. It exists because the adapter cannot derive the answer: only the operator of an air-gapped cluster knows where the driver was placed. That is the test a property has to pass here — the source qualifier and the identifier case stay derived precisely because the adapter *can* derive them, and no property selects a driver version because the version range supersedes the question.
- `BUCKETFS_CONNECTION` is optional because the adapter can derive it. The property names the `CONNECTION` object holding the BucketFS write endpoint and its write credentials, which driver self-install needs; a statement that does not name one is answered by the reserved connection `ADBC_VS_BUCKETFS`, the name this project's own documentation and deployment instructions already give that object. Most clusters run one BucketFS bucket behind every virtual schema, so naming it in every statement is boilerplate rather than a decision.
- The BucketFS write credential is resolved by precedence, and each level is reached only by the *absence* of the one above it. `DRIVER_PATH` set means no BucketFS connection is resolved at all, because that route writes nothing. `BUCKETFS_CONNECTION` set means exactly the connection it names, and neither a connection that does not resolve nor a registry that cannot be reached through it falls through — an explicit property is an instruction, not a preference. Neither property set means the reserved connection `ADBC_VS_BUCKETFS`, and that route alone has a last resort: the driver location `driver-provisioning/driver-path-override` owns, where an operator may have placed the library by hand.
- Two failures reach that last resort, and both describe the cluster rather than the statement. The reserved connection does not resolve, so no write credential exists. Or it resolves and the request for the registry index reaches no host at all, so no version can be resolved to install. `driver-provisioning/driver-path-override` owns what happens then, including the rule that a registry which answered anything at all fails the statement instead, and the rule that a body which stopped arriving after its status did fails it too, on either the index leg or the package leg.
- Falling through on the derived route is safe rather than lax. Exasol enforces access to a `CONNECTION` object at resolution, so a session that cannot resolve the reserved connection was never entitled to its credentials; and the source `CONNECTION` is resolved first on every request, so a connect-back transport that is broken has already failed the statement before the reserved connection is reached. Reachability of a public CDN is likewise a fact about the cluster, not about the request. Neither fall-through is silent: the notes record the pre-placed path and no version, so an operator reads back which route answered.
- The UDF SDK reports every connection-resolution failure as one opaque error, so "no such connection" cannot be told from "no access". The cause is therefore carried into the last-resort error rather than discarded, and an unreachable registry is carried there in its place when that is what blocked self-install, so the error names the failure that actually happened rather than the one the route began with.
- `DRIVER_PATH` is supplied once, at `CREATE`. The adapter records it in `adapterNotes`, so `refresh` reuses the recorded value without the property being supplied again, and `setProperties` may change it.
- `CONNECTION_NAME` names an Exasol `CONNECTION` object whose address is the source's own driver URI, `<scheme>://host[:port]/<qualifier path>`, with the source user and password in the object's user and password fields. The adapter reads it through the UDF SDK's connection accessor, so no credential is ever written into SQL text, into `adapterNotes`, or into a log line. The address's scheme MUST match the named driver, per `vs-adapter/driver-selection`.

## Scenarios

<!-- DELTA:NEW -->
### Scenario: Unknown property fails creation with a named error

* *GIVEN* a `CREATE VIRTUAL SCHEMA` statement setting `DRIVER`, `CONNECTION_NAME`, and also `SCHEMA_NAME` and `TABLE_FILTER`
* *WHEN* the adapter handles the request
* *THEN* the adapter MUST return an error
* *AND* the error message MUST name both `SCHEMA_NAME` and `TABLE_FILTER`
* *AND* the error message MUST list `DRIVER`, `CONNECTION_NAME`, `BUCKETFS_CONNECTION`, and `DRIVER_PATH` as the supported properties
* *AND* the adapter MUST return the error before it resolves any `CONNECTION`, so no source and no BucketFS endpoint is contacted
<!-- /DELTA:NEW -->

<!-- DELTA:NEW -->
### Scenario: Unknown property names are matched as Exasol passes them

* *GIVEN* a `CREATE VIRTUAL SCHEMA` statement setting an unknown property `SCHEMA_NAME` and omitting `DRIVER`
* *WHEN* the adapter handles the request
* *THEN* the adapter MUST return the unknown-property error naming `SCHEMA_NAME`, because the unknown property is checked before a missing one
* *AND* a property name MUST match a supported one exactly as Exasol passes it, so an unquoted `driver` matches `DRIVER` because Exasol folds it to upper case
* *AND* an unknown property set to the empty string MUST read as absent and MUST NOT fail the statement
<!-- /DELTA:NEW -->

<!-- DELTA:NEW -->
### Scenario: Unknown property fails setProperties

* *GIVEN* a virtual schema created with `DRIVER` and `CONNECTION_NAME`
* *WHEN* an `ALTER VIRTUAL SCHEMA ... SET` statement sets `SCHEMA_NAME`
* *THEN* the adapter MUST return the same unknown-property error as creation, naming `SCHEMA_NAME` and listing the supported properties
* *AND* the adapter MUST return the error before it resolves any `CONNECTION`
* *AND* the virtual schema MUST keep the properties and tables it had before the statement
<!-- /DELTA:NEW -->

<!-- DELTA:NEW -->
### Scenario: An unknown property a schema already carries does not fail later requests

* *GIVEN* a virtual schema created by an earlier release whose properties include `SCHEMA_NAME`
* *WHEN* an `ALTER VIRTUAL SCHEMA ... SET` statement changes only supported properties
* *THEN* the adapter MUST NOT fail the statement for `SCHEMA_NAME`, because only the properties a statement sets are checked
* *AND* `refresh` MUST NOT fail for `SCHEMA_NAME`
<!-- /DELTA:NEW -->
