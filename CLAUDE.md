# Project Guide

## Agent skills

### Issue tracker

GitHub Issues (via `gh`). See `docs/agents/issue-tracker.md`.

### Triage labels

Canonical triage label vocabulary. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context (`GLOSSARY.md` and `docs/adr/`). See `docs/agents/domain.md`.

### Project board

GitHub Projects board managed with `board.mjs` (`update-gh-board`); swarms run through `swarm.mjs` (`ticket-swarm`). Config: `docs/agents/board.json`.

## Key docs

- `docs/MAP.md` — repository layout and feature map
- `GLOSSARY.md` — domain terminology

## Build and check

- Rust app: `cargo build`; checks: `cargo fmt --all -- --check`, `cargo clippy --workspace -- -D warnings`, `cargo test --workspace` (see `docs/agents/coding-standards.md`)
- Flutter UI: `cd flutter && flutter analyze`
- Native deps come from vcpkg (`VCPKG_ROOT`); see `README.md`. Layout: `AGENTS.md`, `docs/MAP.md`.
