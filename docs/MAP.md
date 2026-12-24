# Repository Map

RustDesk: remote desktop in Rust, with a Flutter UI.

## Features

- `src/` Rust app: client (`client.rs`, `client/`), server (`server/`: video, audio, clipboard, input, connection), IPC (`ipc.rs`), rendezvous (`rendezvous_mediator.rs`), updater, platform code (`platform/`)
- `src/ui/` legacy Sciter UI (deprecated)
- `flutter/` current UI (desktop and mobile); `flutter/lib/desktop`, `flutter/lib/mobile`, `flutter/lib/common`
- `libs/hbb_common/` shared with the server: protocol, sockets, `Config`
- `libs/base/` client-only: option keys, file transfer, platform code
- `libs/scrap/` screen capture
- `libs/enigo/` input control
- `libs/clipboard/` clipboard
- `libs/virtual_display/`, `libs/remote_printer/`, `libs/portable/` supporting crates
- `res/`, `appimage/`, `flatpak/`, `fastlane/` packaging and assets

## Agent Docs

- `docs/agents/issue-tracker.md` — issue tracker conventions
- `docs/agents/triage-labels.md` — triage label mapping
- `docs/agents/domain.md` — domain doc conventions
- `docs/agents/coding-standards.md` — gates and rules
- `docs/agents/board.json` — GitHub Projects board & swarm config
- `docs/STORIES.md` — user stories
