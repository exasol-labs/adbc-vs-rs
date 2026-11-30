# Tasks: fix-properties-reject-unknown

- [x] Dispatch test: unknown property fails create before any CONNECTION, names all unknown, lists supported set, echoes no value, precedes missing DRIVER, empty value reads as absent
- [x] Dispatch test: unknown property fails setProperties before any CONNECTION
- [x] Dispatch test: recorded unknown property fails neither refresh nor setProperties of supported properties
- [x] Implement `SchemaError::UnknownProperties` and the check in `create_virtual_schema` and `set_properties`
- [x] E2E test: unknown property fails create (unquoted lower-case name) and ALTER SET, schema properties and tables unchanged
- [x] Docs: `docs/create-virtual-schema.md` states other properties are rejected
