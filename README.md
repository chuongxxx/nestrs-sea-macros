# nestrs-sea-macros

Nestrust Rust source for this integration.

Use `#[Entity("languages", base_entity = "id")]` to generate only the required UUID primary key with auto-increment disabled. Omit the id field from the model. The existing `base_entity = true` option still adds the audit columns.
