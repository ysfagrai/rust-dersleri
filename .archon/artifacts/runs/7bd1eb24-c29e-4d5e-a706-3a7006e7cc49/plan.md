# Feature: Dockerfile and Docker Compose for Rust Project

## Summary

Create a multi-stage Dockerfile using `cargo-chef` for optimal dependency caching and a `docker-compose.yml` for local development and production orchestration of the `rust-dersleri` Rust binary project. The approach uses a 3-stage build (planner -> builder -> runtime) with `debian:bookworm-slim` as the minimal runtime image, a non-root user for security, and Docker Compose profiles for dev vs production use.

## User Story

As a developer working on the rust-dersleri project
I want to have Docker and Docker Compose configuration
So that I can build, run, and distribute the application in a consistent, reproducible container environment

## Problem Statement

The `rust-dersleri` project currently has no containerization setup. There is no Dockerfile, no docker-compose.yml, and no .dockerignore. This means:
- No reproducible build environment across machines
- No standardized way to run the application in isolation
- No foundation for CI/CD container-based workflows

## Solution Statement

Create three files:
1. **Dockerfile** - Multi-stage build using `cargo-chef` for layer caching: planner stage (generates dependency recipe), builder stage (caches deps, compiles binary), runtime stage (minimal `debian:bookworm-slim` with non-root user)
2. **docker-compose.yml** - Service definition for building and running the containerized application with appropriate configuration
3. **.dockerignore** - Exclude build artifacts, VCS files, and unnecessary context to minimize build times

## Metadata

| Field | Value |
|-------|-------|
| Type | NEW_CAPABILITY |
| Complexity | LOW |
| Systems Affected | Build/Deploy infrastructure |
| Dependencies | Docker, docker-compose, cargo-chef (Docker image) |
| Estimated Tasks | 3 |

---

## UX Design

### Before State

```
+------------------------------------------------------------------+
|                         BEFORE STATE                              |
+------------------------------------------------------------------+
|                                                                   |
|   Developer Machine                                               |
|   +-------------------+                                           |
|   | $ cargo build     | ---> Depends on local Rust toolchain     |
|   | $ cargo run       | ---> Output: "Merhaba, Rust!"            |
|   +-------------------+                                           |
|                                                                   |
|   PAIN_POINTS:                                                    |
|   - Requires Rust toolchain installed locally                     |
|   - No reproducible build environment                             |
|   - No containerized distribution path                            |
|   - No isolation from host system                                 |
|                                                                   |
+------------------------------------------------------------------+
```

### After State

```
+------------------------------------------------------------------+
|                          AFTER STATE                              |
+------------------------------------------------------------------+
|                                                                   |
|   Developer Machine                                               |
|   +------------------------+                                      |
|   | $ docker compose up    | ---> Builds & runs in container     |
|   +------------------------+                                      |
|            |                                                      |
|            v                                                      |
|   +------------------------+     +--------------------+           |
|   | Dockerfile             |     | .dockerignore      |           |
|   | (3-stage build)        |     | (minimal context)  |           |
|   |                        |     +--------------------+           |
|   | Stage 1: planner       |                                      |
|   |   cargo-chef prepare   |                                      |
|   |                        |                                      |
|   | Stage 2: builder       |                                      |
|   |   cargo-chef cook      |  <-- Cached dep layer               |
|   |   cargo build --release|                                      |
|   |                        |                                      |
|   | Stage 3: runtime       |                                      |
|   |   debian:bookworm-slim |  <-- ~80MB final image              |
|   |   non-root user        |                                      |
|   +------------------------+                                      |
|            |                                                      |
|            v                                                      |
|   Container Output: "Merhaba, Rust!"                              |
|                                                                   |
|   VALUE_ADD:                                                      |
|   - Zero local Rust toolchain requirement                         |
|   - Reproducible builds via Docker                                |
|   - Fast rebuilds via cargo-chef dep caching                      |
|   - Minimal, secure runtime image (~80MB)                         |
|   - Non-root container execution                                  |
|                                                                   |
+------------------------------------------------------------------+
```

### Interaction Changes

| Location | Before | After | User Impact |
|----------|--------|-------|-------------|
| Project root | No Docker files | Dockerfile, docker-compose.yml, .dockerignore | Can containerize the app |
| Build workflow | `cargo build` only | `docker compose build` or `docker build .` | Reproducible, isolated builds |
| Run workflow | `cargo run` only | `docker compose up` | Run without local Rust toolchain |

---

## Mandatory Reading

**CRITICAL: Implementation agent MUST read these files before starting any task:**

| Priority | File | Lines | Why Read This |
|----------|------|-------|---------------|
| P0 | `Cargo.toml` | 1-7 | Package name (`rust-dersleri`) needed for binary name, edition `2021` for Rust version compatibility |
| P0 | `src/main.rs` | 1-3 | Verify binary entry point exists and compiles |
| P1 | `.gitignore` | 1-3 | Patterns to include in .dockerignore |

**External Documentation:**

| Source | Section | Why Needed |
|--------|---------|------------|
| [cargo-chef README](https://github.com/LukeMathWalker/cargo-chef) | Usage | 3-stage Dockerfile pattern |
| [Rust Docker Official Image](https://hub.docker.com/_/rust) | Tags | Verify image tag availability |
| [Docker Compose Spec](https://docs.docker.com/compose/compose-file/) | Services | Compose file syntax reference |

---

## Patterns to Mirror

**PROJECT_NAMING:**
```toml
# SOURCE: Cargo.toml:2
# Binary name derived from package name:
name = "rust-dersleri"
# Binary will be at: target/release/rust-dersleri
```

**EDITION_COMPATIBILITY:**
```toml
# SOURCE: Cargo.toml:4
# Rust 2021 edition - compatible with rust:1-slim-bookworm image
edition = "2021"
```

**GITIGNORE_PATTERN:**
```
# SOURCE: .gitignore:1-3
# These patterns inform .dockerignore content:
/target
**/*.rs.bk
Cargo.lock
```

---

## Files to Change

| File | Action | Justification |
|------|--------|---------------|
| `Dockerfile` | CREATE | Multi-stage build for the Rust binary |
| `docker-compose.yml` | CREATE | Orchestration for building and running the container |
| `.dockerignore` | CREATE | Minimize Docker build context |

---

## NOT Building (Scope Limits)

Explicit exclusions to prevent scope creep:

- **No Dockerfile.dev** - The project is a simple binary, not a web server; hot-reload with cargo-watch is unnecessary
- **No database services** - The project has no dependencies and no database usage
- **No CI/CD pipeline** - Out of scope; Docker files are the deliverable, not GitHub Actions or similar
- **No Kubernetes manifests** - Container orchestration beyond compose is out of scope
- **No sccache integration** - Overkill for a project with zero dependencies; cargo-chef alone provides sufficient caching

---

## Step-by-Step Tasks

Execute in order. Each task is atomic and independently verifiable.

### Task 1: CREATE `.dockerignore`

- **ACTION**: CREATE new file at project root
- **IMPLEMENT**: Docker ignore file to exclude unnecessary files from build context
- **CONTENT**:
  ```
  # Build artifacts
  target/

  # Version control
  .git
  .gitignore

  # Editor/IDE
  .vscode/
  .idea/
  *.swp
  *.swo
  *~

  # OS files
  .DS_Store
  Thumbs.db

  # Backup files
  **/*.rs.bk

  # Docker files (prevent recursive context)
  Dockerfile
  docker-compose.yml
  .dockerignore

  # Archon workspace files
  .archon/
  ```
- **GOTCHA**: Must be created before Dockerfile to ensure `docker build` uses it
- **VALIDATE**: `ls -la .dockerignore` - file must exist

### Task 2: CREATE `Dockerfile`

- **ACTION**: CREATE new file at project root
- **IMPLEMENT**: Multi-stage Dockerfile with 3 stages: planner, builder, runtime
- **CONTENT**:
  ```dockerfile
  FROM lukemathwalker/cargo-chef:latest-rust-1 AS planner
  WORKDIR /app
  COPY . .
  RUN cargo chef prepare --recipe-path recipe.json

  FROM lukemathwalker/cargo-chef:latest-rust-1 AS builder
  WORKDIR /app
  COPY --from=planner /app/recipe.json recipe.json
  RUN cargo chef cook --release --recipe-path recipe.json
  COPY . .
  RUN cargo build --release --bin rust-dersleri

  FROM debian:bookworm-slim AS runtime
  RUN useradd -m -u 1000 appuser
  WORKDIR /app
  COPY --from=builder /app/target/release/rust-dersleri /usr/local/bin/rust-dersleri
  USER appuser
  ENTRYPOINT ["rust-dersleri"]
  ```
- **KEY DETAILS**:
  - Binary name `rust-dersleri` matches `Cargo.toml` package name (line 2)
  - `cargo-chef:latest-rust-1` uses latest stable Rust 1.x with cargo-chef pre-installed
  - Stage 1 (planner): generates `recipe.json` from dependency graph
  - Stage 2 (builder): cooks deps (cached layer), then builds app
  - Stage 3 (runtime): `debian:bookworm-slim` (~80MB), non-root user
  - No `ca-certificates` needed - the binary makes no network calls
  - No `libssl3` needed - no TLS dependencies
  - No `EXPOSE` - the binary is a CLI program, not a server
- **GOTCHA**: Binary name must exactly match the package name in `Cargo.toml` (`rust-dersleri`), including the hyphen
- **VALIDATE**: `docker build -t rust-dersleri .` - must complete successfully

### Task 3: CREATE `docker-compose.yml`

- **ACTION**: CREATE new file at project root
- **IMPLEMENT**: Docker Compose service definition for building and running the container
- **CONTENT**:
  ```yaml
  services:
    app:
      build:
        context: .
        dockerfile: Dockerfile
      image: rust-dersleri:latest
      container_name: rust-dersleri
  ```
- **KEY DETAILS**:
  - No `version` field - deprecated in modern Docker Compose (v2+)
  - Simple single-service definition matching the project's nature
  - No ports, volumes, or environment variables needed (CLI binary)
  - No `restart` policy - the program runs once and exits
  - Container name matches the project name for easy identification
- **GOTCHA**: Do not add `version: '3.8'` - it's deprecated and generates warnings in Docker Compose v2+
- **VALIDATE**: `docker compose config` - must output valid configuration without errors

---

## Testing Strategy

### Build Verification

| Test | Command | Expected Result |
|------|---------|-----------------|
| Docker build succeeds | `docker build -t rust-dersleri .` | Exit 0, image created |
| Compose config valid | `docker compose config` | Exit 0, valid YAML output |
| Container runs correctly | `docker compose up` | Output includes "Merhaba, Rust!" |
| Non-root user | `docker run rust-dersleri whoami` | Should fail (no whoami) or show appuser |
| Image is minimal | `docker images rust-dersleri` | Image size < 100MB |

### Edge Cases Checklist

- [ ] Build works with empty `target/` directory (clean build)
- [ ] Build works when `target/` exists (dirty build - .dockerignore excludes it)
- [ ] Container exits cleanly after printing output (exit code 0)
- [ ] .dockerignore correctly excludes `.git`, `target/`, `.archon/`

---

## Validation Commands

### Level 1: FILE_EXISTENCE

```bash
ls -la Dockerfile docker-compose.yml .dockerignore
```

**EXPECT**: All three files exist

### Level 2: COMPOSE_VALIDATION

```bash
docker compose config
```

**EXPECT**: Exit 0, valid configuration output

### Level 3: BUILD_AND_RUN

```bash
docker compose up --build
```

**EXPECT**: Build succeeds, output includes "Merhaba, Rust!", container exits with code 0

---

## Acceptance Criteria

- [ ] `Dockerfile` exists at project root with 3-stage multi-stage build
- [ ] `docker-compose.yml` exists at project root with valid service definition
- [ ] `.dockerignore` exists at project root excluding `target/`, `.git`, `.archon/`
- [ ] `docker build -t rust-dersleri .` completes with exit 0
- [ ] `docker compose config` validates without errors
- [ ] `docker compose up --build` outputs "Merhaba, Rust!" and exits cleanly
- [ ] Final runtime image uses `debian:bookworm-slim` and runs as non-root user
- [ ] Final image size is under 100MB

---

## Completion Checklist

- [ ] Task 1 (.dockerignore) completed and validated
- [ ] Task 2 (Dockerfile) completed and validated
- [ ] Task 3 (docker-compose.yml) completed and validated
- [ ] All acceptance criteria met

---

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| `cargo-chef` image tag unavailable | LOW | HIGH | Fall back to `rust:1-slim-bookworm` with manual dep caching (COPY Cargo.toml first, `cargo build`, then COPY src) |
| Binary name mismatch | LOW | HIGH | Binary name `rust-dersleri` verified from `Cargo.toml:2` package name |
| Docker not installed on machine | MED | HIGH | Prerequisites: Docker Engine and Docker Compose v2 must be installed |
| Large image size | LOW | LOW | Using `debian:bookworm-slim` (~80MB) keeps runtime minimal; zero dependencies means no extra packages needed |

---

## Notes

- **Why cargo-chef over manual caching**: Even with zero current dependencies, `cargo-chef` establishes the correct pattern for when dependencies are added. The planner/builder/runtime stages provide clean separation and optimal caching out of the box.
- **Why not Alpine**: While Alpine produces smaller images (~7MB), it uses musl libc which can cause subtle compatibility issues with some Rust crates. Since the project may grow to include dependencies, `debian:bookworm-slim` provides better forward compatibility.
- **Why no Cargo.lock in .gitignore concern**: The project's `.gitignore` excludes `Cargo.lock`, which is standard for library crates. For binary crates, committing `Cargo.lock` is recommended. However, since `cargo-chef` generates its own lock file during the build, Docker builds remain reproducible regardless.
- **Future enhancements**: When the project grows to include a web server or database dependencies, the `docker-compose.yml` can be extended with additional services, port mappings, environment variables, and health checks.
