# AGENTS.md

## Cursor Cloud specific instructions

**CloudCatFM** is intended as a finance management project. The repository currently contains only a root `README.md` stub—no application source, dependency manifests, Docker Compose, or CI configuration.

### Current state

| Area | Status |
|------|--------|
| Application code | Not present |
| Dependencies (`package.json`, `pyproject.toml`, etc.) | Not present |
| Services to run | None defined |
| Lint / test / build commands | None defined |

The VM update script is a no-op (`true`) until dependency files exist in the repo.

### VM toolchain (available for future development)

When code is added, these runtimes are typically available on Cursor Cloud VMs without extra system setup:

- **Node.js** via nvm (e.g. `node`, `npm`, `pnpm`, `yarn`)
- **Python 3** (`python3`, `pip`)
- **Go** and **Rust** (`go`, `rustc` / `cargo`)

Check versions with `node -v`, `python3 --version`, etc. Docker is not assumed unless the repo adds compose files and documents installation.

### When application code is added

Update both the VM **update script** (via `SetupVmEnvironment`) and this section with:

1. How to install dependencies (exact commands, lockfile-aware package manager).
2. How to start required dev services (ports, env files, compose profiles).
3. How to run lint, tests, and the dev server(s)—prefer pointing to `README.md` or `package.json` scripts rather than duplicating long command lists here.

Non-obvious gotchas discovered during setup (e.g. hot reload not picking up new packages, required env vars without defaults) belong in this section.
