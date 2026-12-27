---
name: change-endpoint
description: Add a new endpoint or change an existing one (route, HTTP status codes, request/response shape) end to end across route, service, repository, OpenAPI, tests, and docs. Use for any API behavior change in this project.
---

# Change an endpoint

The API contract (endpoints, status codes, response shapes) is an invariant:
confirm the change with the user and make sure an issue exists before editing.

Paths below are repository-root paths.

1. **Model** — update `src/models/player.rs` only if the request or response
   shape changes; a schema change also needs the `change-data` skill.
2. **Repository** — add the query to `src/repositories/player_repository.rs`
   with the Diesel DSL, returning `QueryResult<T>`. Only repositories touch
   Diesel.
3. **Service** — add the function to `src/services/player_service.rs`
   taking `&mut SqliteConnection` and returning `Result<T, E>` with a domain
   error enum (`PlayerServiceError`, `CreateError`, `UpdateError`, or a new
   one); propagate with `?`, never `unwrap()` or `expect()`.
4. **Route** — add the handler to `src/routes/players.rs` with
   `#[openapi(tag = "Players")]` above the Rocket method attribute, map each
   error variant to a `Status`, and add it to `openapi_get_routes_spec!` in
   `get_routes_and_docs`. Mutations use the squad number, never the UUID;
   PUT preserves the existing UUID and squad number.
5. **Doc comments** — document the handler (`///`): path parameters, request
   body, and every returned status.
6. **Tests** — add cases to `tests/player_routes_tests.rs` and, for service
   logic, `tests/player_service_tests.rs` (conventions load from
   `.claude/rules/testing.md`).
7. **Docs** — update `rest/players.rest`, the endpoint table in `README.md`,
   and the matching path instructions in `.coderabbit.yaml`; add an ADR (see
   the `create-adr` skill) if the change alters an accepted decision such as
   status codes, PUT semantics, or the key design.
8. Run `/pre-commit`.
