---
title: Domain-specific Architecture
parent: Development
nav_order: 3
permalink: /development/domain-architecture/
---

# Domain-specific Architecture
{: .no_toc }

Advanced
{: .label .label-purple }

1. TOC
{:toc}

---

## Sample

Desktop: the app talks to the root daemon.

```kotlin
val vpn = VpnViewModel(
    DaemonBackend(Path.of(socket)),
    LocalStore(),
    scope
)
```

Android: the daemon's logic runs inside the app.

```kotlin
engine = SqrlEngine(
    stateDir = files.resolve("engine"),
    driver = GoTunnelDriver(this),
    // ...
)

vpn = VpnViewModel(engine, store, scope)
```

## My contributions

I worked on the app's architecture and looked at how the desktop and Android versions handle the VPN connection differently. I also looked at how both of them can share the same main app logic even though their backends aren't the same.

## What aspects of your software architecture arise because of the domain your program operates in or the technology it employs?

Since it's a VPN, the app has to work with the operating system's networking and manage the VPN tunnel. Desktop and Android do this differently. On desktop the app talks through a socket to a separate daemon that runs as root, and on Android the VPN engine runs inside the app itself.

## What domain-specific/technology-specific problem do your architectural choices solve?

The main problem is that every operating system has its own way of handling VPN connections. If we tried to use the exact same code on both platforms, we'd run into problems with each one's networking rules and permissions.

## How does your solution solve these issues?

Both versions share one VpnViewModel, but each platform gets its own backend. The desktop version uses DaemonBackend to talk to the separate daemon, and Android starts up SqrlEngine with GoTunnelDriver. So both platforms get to share most of the app's logic even though what's underneath is different.

---

[← Previous: Medium-scale architecture]({{ '/development/architecture/' | relative_url }}) &nbsp;·&nbsp; 3 of 16 &nbsp;·&nbsp; [Next: Testing strategies →]({{ '/verification/testing-strategies/' | relative_url }})
