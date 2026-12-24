# Glossary

| Term | Definition |
| ---- | ---------- |
| Peer | A computer running RustDesk, identified by an ID. |
| Controlled side | The peer whose screen is shared (runs the server part). |
| Controlling side | The peer that views and drives the other (runs the client part). |
| Rendezvous server (hbbs) | Server that lets two peers find each other. |
| Relay server (hbbr) | Server that carries traffic when peers cannot connect directly. |
| Connection manager (CM) | Window on the controlled side that shows and manages incoming sessions. |
| hbb_common | Submodule shared between client and server: protocol, sockets, config. |
