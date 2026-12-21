---
name: upgrade-runtime
description: Upgrade the Rust toolchain or a major dependency, updating every place the version is pinned (rust-toolchain.toml, Cargo.toml, Cargo.lock, Dockerfile, CI/CD, docs). Use for Rust toolchain upgrades or major crate bumps.
---

# Upgrade the runtime

`rust-toolchain.toml`, dependencies, CI/CD, and Docker are on the "ask before
changing" list: confirm the target version with the user and make sure an
issue exists first. This skill is the only approved way to change the
toolchain version.

Rust has no LTS line: target the latest stable release. Patch and minor
dependency bumps are handled by Dependabot and do not need this skill.

## Where the version lives

| File | What to change |
| ---- | -------------- |
| `rust-toolchain.toml` | `channel` (rustup and CI pick it up automatically) |
| `Cargo.toml` | `rust-version` if set, `edition` if a new one is adopted, and every major dependency that needs a new release |
| `Cargo.lock` | regenerate with `cargo update` |
| `Dockerfile` | `rust:<version>-slim-<distro>` builder image |
| `.github/workflows/rust-cd.yml` | pinned `toolchain` input |
| `README.md` | version or edition mentions in Prerequisites |

## Steps

1. Toolchain upgrade only (skip for a dependency-only upgrade, which must not
   change the toolchain without separate approval): update
   `rust-toolchain.toml`, then confirm rustup selects it with
   `rustc --version` from the repository root.
2. Update every other affected file in the table; search for the old version (for
   example `1.88`) to catch anything missed. Do not edit accepted ADRs.
3. Read the release notes for new lints and breaking changes; fix
   `cargo clippy --all-targets --all-features -- -D warnings` findings.
4. Run `cargo test` and `cargo tarpaulin --fail-under 80`.
5. Run `docker compose build` and `docker compose up` to confirm the image
   starts and `GET /health` returns `200`.
6. If the upgrade changes an architectural decision, add an ADR (see the
   `create-adr` skill).
7. Run `/pre-commit`.
