---
title: Medium-scale Architecture
parent: Development
nav_order: 2
permalink: /development/architecture/
---

# Medium-scale Architecture
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Sample

My sample is the frontend: [`sqrl-shared/`](https://github.com/grinnell-csc324-fall-2026/vpn/tree/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared) (the screens, view model and models that both apps share) and [`sqrl-app/`](https://github.com/grinnell-csc324-fall-2026/vpn/tree/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-app) (the desktop app around them). The layers are written up in [`ARCHITECTURE.md`, lines 152-158](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-core/docs/ARCHITECTURE.md#L152-L158).

The whole system, from the repo's own diagram ([`system.svg`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-core/docs/diagrams/system.svg)):

![System overview: client, auth server, gateways]({{ '/assets/images/diagram-system.svg' | relative_url }})

And the app's modules ([`modules-app.svg`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-core/docs/diagrams/modules-app.svg)):

![The app's modules]({{ '/assets/images/diagram-modules-app.svg' | relative_url }})

## My contributions

I designed and built the frontend, which includes the screens, `VpnViewModel`, the `VpnBackend` interface, and the desktop app shell. I also set up the AWS server that the sign-in server and gateway run on. Leo wrote the Go side, which is the daemon, the sign-in server, and the gateway, and Jake designed the SQLite database. The two diagrams are the team's and come from the repo.

## What architectural pattern does your program employ?

At the top level our program is client-server. The client on your computer talks to a sign-in server, which handles accounts and the list of servers, and to gateway servers, which are the actual VPN. Once you are connected, your traffic goes straight to the gateway over WireGuard. This means that the sign-in server isn't in the middle of anything, and it can even go down without disconnecting anyone. Jake's SQLite database is meant to be the data layer behind the sign-in server.

Inside the client there is a second split. A small daemon runs as root and owns the tunnel, while the app runs as a normal user and just sends it commands. On Linux you need root to change routes and network interfaces, but I didn't want the whole app running as root, because then any bug in the user interface could mess with your network settings. So the root part stays small and the app doesn't need any special permissions.

The app itself follows MVVM (model, view, view model). The Compose screens read state from a view model and call its functions, the view model talks to the `VpnBackend` interface, and only the backend knows anything about the socket.

## What components result from this pattern in your program?

On my side there are four layers:

- The screens (home, server picker, settings, and dialogs), which only draw the state and pass clicks along.
- `VpnViewModel`, which holds all of the user interface state and decides what to do.
- `VpnBackend`, which is the line between the user interface and whatever is actually running the VPN.
- The IPC client, which speaks the daemon's protocol over the socket.

Behind that are Leo's parts: `sqrl-daemon` on the user's computer, and `sqrl-auth` and `sqrl-gateway`, which run on the EC2 server I set up. The Android app is a second shell around the same screens and view model, with the daemon's logic built in.

## What technologies and/or libraries make up each component?

| Component | Technologies |
|:---|:---|
| Screens | Kotlin 2.4, Compose Multiplatform 1.12 (desktop), Jetpack Compose (Android), Material 3 |
| View model | Kotlin, kotlinx-coroutines, Compose state (`mutableStateOf`) |
| IPC client | kotlinx-serialization, JSON lines over a Unix socket |
| Daemon, sign-in server, gateway | Go, WireGuard, nftables, systemd |
| Database | SQLite (Jake's) |
| Server | AWS EC2, security groups, Let's Encrypt certificates |
| Build and CI | Gradle 8.14, GitHub Actions |

The app talks to the daemon in JSON lines over the Unix socket. The daemon talks to the servers over HTTPS (TLS 1.3 only), and the traffic itself is WireGuard over UDP port 51820.

---

[← Previous: Medium-scale abstraction]({{ '/development/abstraction/' | relative_url }}) &nbsp;·&nbsp; 2 of 13 &nbsp;·&nbsp; [Next: Testing strategies →]({{ '/verification/testing-strategies/' | relative_url }})
