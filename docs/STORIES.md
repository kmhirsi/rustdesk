# Stories

RustDesk is a remote desktop app: one person controls another computer, or helps from afar.

## The desktop app

Part: `flutter/` on top of `src/`.

### Control a remote computer

A user enters a peer ID and password and sees and drives the other screen.

1. The user opens the app and types the peer ID. `flutter/lib/desktop/pages/connection_page.dart`
2. The client finds the peer through the rendezvous server. `src/rendezvous_mediator.rs`
3. The client and peer set up the session and keys. `src/client.rs`
4. Video arrives and is drawn; keys and mouse go back. Frame: the remote desktop in a window. `src/server/video_service.rs`

### Transfer files

A user sends or fetches files between the two computers.

1. The user opens the file manager in a session. `flutter/lib/desktop/pages/file_manager_page.dart`
2. The transfer runs over the session. `libs/base/src/fs.rs`

### Let someone connect to this computer

The user shares the ID and a password, and accepts or refuses the incoming connection.

1. The user reads the ID and password on the home page. `flutter/lib/desktop/pages/desktop_home_page.dart`
2. The service accepts the connection and shows the connection manager. `src/server/connection.rs`

## The command line

Part: `src/`.

### Run RustDesk as a background service

The service starts with the system, keeps the ID reachable and runs the screen, input and audio servers.

1. The user installs and starts the service. `src/service.rs`
2. The server module serves video, audio, clipboard and input. `src/server.rs`
