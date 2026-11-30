# Intent: fix-properties-reject-unknown

Source: https://github.com/exasol-labs/adbc-vs-rs/issues/15

## Interview

- Q: Spec home, `virtual-schema-properties` or `create-virtual-schema`? → A: `virtual-schema-properties`
- Q: Schemas from earlier releases carrying a stray property: validate the merged set, or only new properties? → A: Only new properties
- Q: Unknown property set to the empty string? → A: Reads as absent
- Q: Several unknown properties: name all or the first? → A: All of them

## Directions

- [D1] The unknown-property check runs before the missing-property check; a definition copied from the JDBC adapter then reports its real fault, not a missing `DRIVER`.
- [D2] Names match exactly as Exasol delivers them, which is upper case for an unquoted name; Exasol rejects a quoted property name, so no other spelling reaches the adapter.
- [D3] `refresh` runs no unknown-property check; with "only new properties", the properties it carries were all accepted by an earlier statement or an earlier release.
- [D4] A `setProperties` that clears an unknown property with an empty value is accepted, since only non-empty set values are checked; this is how an operator removes a stray property an earlier release recorded.
