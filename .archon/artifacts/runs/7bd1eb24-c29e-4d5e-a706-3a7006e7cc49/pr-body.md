## Summary

Add Docker infrastructure for the `rust-dersleri` Rust binary project:
- Multi-stage Dockerfile using `cargo-chef` for optimal dependency caching
- `docker-compose.yml` for local build and run orchestration
- `.dockerignore` to minimize build context

## Changes

| File | Action | Description |
|------|--------|-------------|
| `.dockerignore` | CREATE | Excludes `target/`, `.git`, `.archon/`, and other non-essential files from Docker build context |
| `Dockerfile` | CREATE | 3-stage multi-stage build (planner → builder → runtime) using cargo-chef, debian:bookworm-slim runtime with non-root appuser |
| `docker-compose.yml` | CREATE | Service definition for building and running the container with image tagging |

## Tests

No unit tests applicable — this feature consists of Docker infrastructure files. Validation was performed via Docker build and runtime checks:

| Validation | Command | Result |
|-----------|---------|--------|
| File existence | `ls -la Dockerfile docker-compose.yml .dockerignore` | All 3 files present |
| Compose syntax | `docker compose config` | Valid configuration |
| Build & run | `docker compose up --build` | Output: "Merhaba, Rust!", exit code 0 |
| Non-root user | `docker run --entrypoint id rust-dersleri` | uid=1000(appuser) |
| Image size | `docker image inspect` | 27.0 MB (under 100MB target) |

## Validation

- [x] `Dockerfile` exists at project root with 3-stage multi-stage build
- [x] `docker-compose.yml` exists at project root with valid service definition
- [x] `.dockerignore` exists at project root excluding `target/`, `.git`, `.archon/`
- [x] `docker compose config` validates without errors
- [x] `docker compose up --build` outputs "Merhaba, Rust!" and exits cleanly
- [x] Final runtime image uses `debian:bookworm-slim` and runs as non-root user
- [x] Final image size is under 100MB (27.0 MB)

## Implementation Notes

No deviations from plan. All acceptance criteria met.

---

**Plan**: `.archon/artifacts/runs/7bd1eb24-c29e-4d5e-a706-3a7006e7cc49/plan.md`
**Workflow ID**: `7bd1eb24-c29e-4d5e-a706-3a7006e7cc49`
