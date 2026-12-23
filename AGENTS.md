# Repository Guidelines

## Project Structure & Module Organization

Machinist uses Go for its CLI, control plane, and workers, with an embedded React/Vite interface. `cmd/machinist/` contains the entry point. Packages under `internal/` handle CLI commands, TOML configuration, process execution, HTTP/SQLite storage, managed workers, triggers, and protocol types. Frontend source is in `internal/controlplane/web/src/`; its tracked `dist/` bundle is embedded into Go. Tests sit beside source files. `examples/` contains configuration, prompts, and workflows; `evals/` contains Python evaluations. Documentation lives in `docs/`, with deployment assets in `deploy/` and maintenance scripts in `scripts/`.

## Build, Test, and Development Commands

Use Go 1.26.6, Node.js 22.22.2 or compatible newer, npm, Git, `just`, and Python 3 for evaluations.

- `just build`: install frontend dependencies, build embedded assets, and produce `bin/machinist`.
- `just local`: start the control plane and worker using `examples/config.toml` and machine-owned `~/.machinist/worker.toml`, respectively.
- `just check`: run frontend tests/build, Go formatting checks, Python evaluations, `go vet`, race-enabled Go tests, and Go builds.
- `just test`: run `go test -race ./...`.
- `go test ./internal/runner`: test one Go package.
- From `internal/controlplane/web/`, run `npm ci`, `npm test`, and `npm run build` for frontend work. Commit rebuilt `dist/` assets when frontend source changes.

## Coding Style & Naming Conventions

Format Go with `gofmt` using standard tab indentation; use lowercase package names and descriptive exported identifiers. Follow existing JavaScript/JSX style: two-space indentation, double quotes, semicolons, camelCase helpers, and PascalCase components. Frontend module filenames commonly use kebab-case. No dedicated JavaScript lint or formatting script is configured.

## Testing Guidelines

Use Go's `testing` package with `*_test.go` files and `TestXxx` functions. Frontend tests use Node's built-in test runner in `src/*.test.js`; Python evaluations use `unittest` and `test_*.py`. Add tests for changed behavior and run `just check` before submitting. No numeric coverage threshold is specified.

## Commit & Pull Request Guidelines

Use Conventional Commits, as in `fix(managedworker): continue after stale completion`. Keep changes focused. Follow the PR template: describe the problem, link an existing issue, summarize changes, list exact verification commands and browser checks for UI work, and note risks. Update `ARCHITECTURE.md` when boundaries or contracts change. Changes to `main` require a PR and passing `check` status. Never commit credentials, local configuration, databases, or run artifacts; report vulnerabilities through `SECURITY.md`.
