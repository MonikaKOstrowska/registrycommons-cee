# Connector Interface

Each registry connector implements the following methods:

- fetch(identifier): retrieve raw record from registry API
- normalize(raw_record): map to shared schema
- validate(record): check required fields
- add_provenance(record, metadata): attach provenance metadata

Connectors are registry-specific. Shared schema and provenance model are defined in SCHEMA.md.
