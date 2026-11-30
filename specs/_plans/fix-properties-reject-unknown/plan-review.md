# Plan Review Findings: fix-properties-reject-unknown

## Summary
- Axes checked: 4/4
- Total findings: 5 (Blockers: 0, Findings: 5)
- Intent Fidelity blockers: 0

## Intent Fidelity
No objection: axis checked. The issue asks to reject every property outside `DRIVER`, `CONNECTION_NAME`, `BUCKETFS_CONNECTION`, `DRIVER_PATH` with an error naming the property and listing the supported set, before any CONNECTION is resolved. Scenarios 1 and 3 state exactly that. The issue says "Cover createVirtualSchema, refresh, and setProperties"; D3 runs no check on `refresh`, which follows from the interview answer "Only new properties" (a `refresh` request sets none), and scenario 4 states the `refresh` behavior, so this is not a scope reduction. The spec home moved from `create-virtual-schema` to `virtual-schema-properties` by interview answer. No scope creep: the docs line and patch bump are required by project rules.

#### [INTENT_GAP] FINDINGS
- Location: `virtual-schema-properties/spec.md` § Scenario: An unknown property a schema already carries does not fail later requests; `intent.md` § Directions
- Issue: An operator whose schema carries a stray `SCHEMA_NAME` from an earlier release has no stated way to remove it. `plan.md` § Requirements says `set_properties` checks "the non-null top-level `properties`" and skips empty values, so `ALTER VIRTUAL SCHEMA ... SET SCHEMA_NAME=''` (or a null removal) would pass, but no direction or scenario says clearing an unknown property is allowed.
- Fix: Add a direction stating that a `setProperties` that removes an unknown property (null or empty value) is accepted, and add a step to scenario 4: "*AND* an `ALTER VIRTUAL SCHEMA ... SET SCHEMA_NAME=''` statement MUST NOT fail for `SCHEMA_NAME`". Cover it in `recorded_unknown_property_fails_no_later_request`.

## Feasibility

#### [NFR_IGNORED] FINDINGS
- Location: `plan.md` § Requirements, row "Error"; `virtual-schema-properties/spec.md` § Scenario: Unknown property fails creation with a named error
- Issue: A definition copied from another adapter can carry credentials as property values (for example `PASSWORD=...` or a JDBC URL with a password). AGENTS.md requires that "Credentials never appear in errors." The plan's error carries `Vec<String>` of names, which is safe, but neither the plan nor the scenario states that values are never echoed, so an implementation that prints `NAME='value'` would pass every planned test.
- Fix: Add a step to scenario 1: "*AND* the error message MUST NOT contain any property value". Assert it in `unknown_property_fails_create_before_any_connection` with an unknown property whose value is a sentinel string.

No other objection: the check is pure JSON inspection placed before `discover`, so it adds no I/O, no ordering dependency on CONNECTION resolution, and no concurrency concern. Checked `create_schema.rs` `create_virtual_schema`, `set_properties`, `open`, `read_properties`, `optional_property`.

## Requirement Quality

#### [AMBIGUOUS_REQUIREMENT] FINDINGS
- Location: `virtual-schema-properties/spec.md` § Scenario: Unknown property names are matched as Exasol passes them
- Issue: The scenario's GIVEN ("setting an unknown property `SCHEMA_NAME` and omitting `DRIVER`") supports only the first THEN (precedence). The next two steps ("an unquoted `driver` matches `DRIVER`" and "an unknown property set to the empty string MUST read as absent") describe different inputs the GIVEN does not set up, so no single test follows from the scenario as written, and the title names only the case-matching rule.
- Fix: Split into scenarios whose GIVEN sets up each case: (a) "Unknown property is reported before a missing one" (GIVEN omits `DRIVER`, sets `SCHEMA_NAME`), (b) "Property names match as Exasol folds them" (GIVEN an unquoted lower-case `driver` and `schema_name`; THEN `driver` is accepted and the error names `SCHEMA_NAME`), (c) "Unknown property with an empty value reads as absent" (GIVEN `SCHEMA_NAME=''` plus valid `DRIVER` and `CONNECTION_NAME`; THEN no unknown-property error). Update the Scenario Coverage table to map each.

#### [COMPLETENESS_GAP] FINDINGS
- Location: `plan.md` § Verification, Scenario Coverage row "Unknown property fails setProperties"
- Issue: The scenario requires "the adapter MUST return the error before it resolves any `CONNECTION`" for `setProperties`, but the row maps it only to the E2E test, which cannot observe connection resolution (the schema's CONNECTION is valid there). Only the dispatch tier with `FakeCtx` and no registered CONNECTION proves that step, and no dispatch test sends a `setProperties` with an unknown top-level property.
- Fix: Add a dispatch test `unknown_property_fails_set_properties_before_any_connection` in `crates/adbc-vs-adapter/tests/dispatch_test.rs` that sends a `setProperties` request with `SCHEMA_NAME` in top-level `properties` and no CONNECTION registered, and map the scenario to it as well as to the E2E test.

#### [COMPLETENESS_GAP] FINDINGS
- Location: `plan.md` § Verification, prose under Scenario Coverage
- Issue: Scenario 3 requires "the virtual schema MUST keep the properties and tables it had before the statement", but the E2E test only "asserts the same error and that the schema's tables are unchanged". Whether Exasol rolls back the property on an adapter error is not checked.
- Fix: Extend `unknown_property_fails_create_and_set_properties` to assert that `SYS.EXA_ALL_VIRTUAL_SCHEMA_PROPERTIES` holds no `SCHEMA_NAME` row for the schema after the failed `ALTER`.

No `[REQUIREMENT_CONFLICT]`: the existing scenario "Missing required property fails with a named error" sets no unknown property, so D1's precedence does not contradict it; `speq plan validate fix-properties-reject-unknown` passes. No `[BACKGROUND_DRIFT]`: the Background is unchanged from the recorded spec.

## Design Depth
No objection: axis checked. The supported set is one constant in `create_schema`, which `specs/architecture.md` already names as owner of "property names", so the decision has one owner (information hiding). The check is a pure function over the request JSON, with no I/O (dependencies point inward). The architecture Data Flow already states "properties are validated before any CONNECTION is resolved", so no architecture delta is needed. No `ADR: yes` directions, so no `[ADR_OVERPROMOTION]`. ADR digest checked (`default-bucketfs-connection`, `fallback-scoped-to-reserved-connection-route`): neither constrains the accepted property set, so no `[ADR_CONFLICT]`.
