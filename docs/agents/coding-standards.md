# Coding standards

RustDesk is a Rust workspace (`src/`, `libs/*`) with a Flutter UI (`flutter/`). The gates below are what `swarm.checks` in `docs/agents/board.json` runs.

| Gate   | Command                                    | Notes                                   |
| ------ | ------------------------------------------ | --------------------------------------- |
| Format | `cargo fmt --all -- --check`               | `rustfmt` defaults; fix with `cargo fmt --all` |
| Lint   | `cargo clippy --workspace -- -D warnings`  | Warnings are errors                     |
| Tests  | `cargo test --workspace`                   | Needs the vcpkg native deps (see `README.md`) |

No type gate is separate: the Rust compiler runs inside clippy and test.

## Rules

- No new `unsafe` without a one-line `// SAFETY:` comment.
- Put client-only code in `libs/base`, not `libs/hbb_common` (a submodule shared with the server).
- Read option keys through `base::config::keys`.
- Dart code follows `flutter/analysis_options.yaml`; run `flutter analyze` in `flutter/`.
- A lint suppression (`#[allow(...)]`) needs a reason in a comment next to it.

## Hooks

`.githooks/pre-commit` runs `rustfmt --check` on the staged Rust files (the tree as a whole is not fmt-clean yet, so `swarm.checks` carries the full `cargo fmt` gate). Enable it once per clone with `git config core.hooksPath .githooks`. The full gate set runs in CI (`.github/workflows/ci.yml`).
