# CLAUDE.md

## Overview

REST API for managing football players built with Rust and Rocket. Implements CRUD operations with SQLite persistence (Diesel ORM, r2d2 connection pool, bundled libsqlite3), a four-layer architecture, version-controlled migrations, and Serde JSON serialization.

## Structure

**Layer rule**: `Routes → Services → Repository → State`. Routes must not contain business logic. Services must not reference Diesel or SQL directly. Repositories own all data access. State manages the connection pool.

**Keys**: the UUID `id` is the surrogate key, used only by `GET /players/{uuid}` (admin lookup); `squad_number` is the natural key, used by `PUT` and `DELETE /players/squadnumber/{squad_number}`. Both are **immutable once set**: on `PUT`, the existing record's UUID and squad number are preserved and the request body values are ignored.

## Coding Guidelines

- **Naming**: snake_case (functions/variables/files), PascalCase (types/traits/structs)
- **Ownership**: minimize `.clone()` calls; prefer references
- **Errors**: `Result<T, E>` with domain-specific error enums; never `unwrap()` or `expect()` in production paths; always propagate with `?`
- **Safety**: no blocking operations in async handlers; no global mutable state without `Mutex`
- **Tests**: integration tests only, in `tests/`, with AAA sections and shared fixtures (conventions load from `.claude/rules/testing.md`)
- **Avoid**: `unwrap()`/`expect()` in production, unnecessary `.clone()`, blocking in async handlers, missing `?` propagation

## Commands

```bash
cargo run                                              # port 9000 (STORAGE_PATH overrides storage/players-sqlite3.db)
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cargo tarpaulin --fail-under 80                        # coverage
```

Run `/pre-commit` for the full checklist before proposing a commit.

## Agent Mode

### Proceed freely

- Route handlers and HTTP response mapping
- Service layer business logic
- Integration tests (AAA pattern)
- Doc comments (`///`) on public items
- README and documentation updates
- Bug fixes within existing patterns

### Ask before changing

- Architecture (adding/removing layers)
- Dependencies (`Cargo.toml`)
- CI/CD configuration (`.github/workflows/`)
- `Rocket.toml` server configuration
- `rust-toolchain.toml`

### Never modify

- `.env` files
- Seed data in `migrations/` (without discussion)
- The migration files directly — schema changes go through new versioned migrations
- Port configuration (9000)
- `rust-toolchain.toml` toolchain version, except through an approved `upgrade-runtime`
- The surrogate/natural key design (UUID for GET, squad number for PUT/DELETE)

### Creating Issues

This project uses Spec-Driven Development (SDD): discuss in Plan mode first, create a GitHub Issue as the spec artifact, then implement. Always offer to draft an issue before writing code. See the `create-issue` skill.

### Key workflows

- **Add or change an endpoint**: `change-endpoint` skill
- **Change the schema or seed data**: `change-data` skill
- **Upgrade Rust or a major dependency**: `upgrade-runtime` skill
- **Record an architectural decision**: `create-adr` skill

**After completing work**: Propose a branch name (e.g. `feat/123-add-player-stats`) and a commit message following Conventional Commits, ending with the `Co-Authored-By` line Claude Code provides for the model in use. Do not create a branch, commit, or push until the user explicitly approves.

## Invariants (never change without explicit discussion)

- **Port**: 9000
- **API contract**: endpoints, HTTP status codes, and response shapes are fixed; do not change them without explicit discussion
- **Commit format**: `type(scope): description (#issue)` — max 80 chars
- **Conventional Commits types**: `feat` `fix` `chore` `docs` `test` `refactor` `ci` `perf`
- **CHANGELOG.md** `[Unreleased]` section must be updated before every commit

## Architecture Decision Records

Architectural decisions are documented in [`docs/adr/`](docs/adr/README.md) (ADR-0001–0011). When proposing structural changes, check the ADR index first. When a decision changes, write a new ADR and mark the existing one `Deprecated` or `Superseded` (see the `create-adr` skill).

## Claude Code

- Run `/pre-commit` to execute the full pre-commit checklist for this project.
- Run `/pre-release` to prepare and tag a release (user-invoked only).
