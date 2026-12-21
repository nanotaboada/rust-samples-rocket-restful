---
paths:
  - "tests/**"
---

# Testing

- **Strategy** (ADR-0007): integration tests only, in `tests/`, importing from
  the library crate (`rust_samples_rocket_restful::`). No mocks or stubs:
  use fixture functions for test data.
- **Structure**: Arrange / Act / Assert with `// Arrange`, `// Act`,
  `// Assert` section comments and no other comments between sections.
  Verify complete response objects, not just status codes.
- **Naming**: `test_request_{method}_{endpoint}_{condition}_response_{verification}`,
  e.g. `test_request_get_players_all_response_status_ok`.
- **Databases** (defined in `src/state/player_collection.rs`):
  - `initialize_test_database()`: in-memory pool (`max_size(1)`) with all
    migrations applied and the 26 seeded players
  - `initialize_empty_test_database()`: in-memory pool with schema only (first
    migration, no seed rows)
  - Call `pool.get().expect("pool connection")` for the
    `&mut SqliteConnection` that service functions take.
- **Fixtures** (`tests/common`): `player_request_for_creation()`,
  `player_request_for_update()`, `EXISTING_PLAYER_ID`,
  `NONEXISTENT_PLAYER_ID`, `UNKNOWN_PLAYER_ID`. Never hardcode a UUID string
  inline.
- Coverage target: 80% (`cargo tarpaulin --fail-under 80`).
