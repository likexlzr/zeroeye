# Contributing to zeroeye

Welcome! This guide walks you through setting up a working development environment and submitting quality pull requests.

## Development Setup

### Prerequisites

- **Python 3.9+** — for repo tooling and build orchestration
- **Git** — for version control

Additional dependencies depend on which modules you modify:

| Module | Language | Key Tools |
|--------|----------|-----------|
| Backend | Rust | `rustup`, `cargo`, `protobuf-compiler` |
| Frontend | TypeScript/React | Node.js 22+, `npm` |
| Market | Go | `golang-go` |
| Frailbox | C | `gcc`, `make` |
| Engine | C++ | `g++`, `cmake` (≥3.28) |
| Compliance | Java | OpenJDK 21 |
| OpenAPI | Haskell | `ghc`, `cabal` |

### Clone & Build

```bash
git clone https://github.com/lobster-trap/zeroeye
cd zeroeye

# Run the full build (generates diagnostic artifacts)
python3 build.py
```

The build script (`build.py`) orchestrates module compilation and generates encrypted diagnostic artifacts in `diagnostic/`. These artifacts **must** be included in every PR.

## Pull Request Workflow

1. **Fork** the repository
2. **Create a branch** — use a descriptive name like `fix/api-timeout` or `feat/connector-retry`
3. **Make your changes** — follow the code style rules below
4. **Run the build** — `python3 build.py` (generates `diagnostic/build-*.logd` and `diagnostic/build-*.json`)
5. **Commit** — include the generated diagnostic files
6. **Open a PR** — use the [pull request template](.github/pull_request_template.md)

### PR Checklist

- [ ] Changes are scoped to a single purpose
- [ ] `python3 build.py` runs successfully
- [ ] Diagnostic artifacts (`diagnostic/build-*.logd` and `diagnostic/build-*.json`) are committed
- [ ] No unrelated files are included

## Code Style

This project uses [EditorConfig](.editorconfig) for consistent formatting. Install the EditorConfig plugin for your editor, or follow these key rules:

- **Python / Rust / C / C++**: 4 spaces, no tabs
- **TypeScript / JavaScript / YAML / JSON / Markdown / Shell / CSS / HTML / Lua**: 2 spaces, no tabs
- **Go / Makefile**: tabs
- **Charset**: UTF-8
- **Line endings**: LF
- **Trailing whitespace**: trimmed

## Need Help?

Open an issue or comment on an existing one — we're happy to help new contributors get started.
