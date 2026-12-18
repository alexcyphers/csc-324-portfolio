---
title: Medium-scale Abstraction
parent: Development
nav_order: 1
permalink: /development/abstraction/
---

# Medium-scale Abstraction
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Sample

sqrl-shared/core/src/main/kotlin/moe/sqrl/app/vpn/VpnBackend.kt, [lines 31-60](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/core/src/main/kotlin/moe/sqrl/app/vpn/VpnBackend.kt#L31-L60)

```kotlin
interface VpnBackend {
    val link: StateFlow<DaemonLink>

    fun start(scope: CoroutineScope)

    suspend fun status(): State
    ...
    suspend fun login(accountId: String): LoginResult
    suspend fun logout(): State
    suspend fun servers(): List<ApiServer>
    ...
    suspend fun connect(params: ConnectParams): State
    suspend fun disconnect(): State
    ...
}
```

## My contributions

I worked on the backend side of the VPN app and looked at how the UI talks to the VPN daemon. The project uses one shared interface so different backends can do the same things without needing totally different UI code for each one.

## What functionality does your code sample abstract away?

VpnBackend hides how the VPN actually does things like logging in, getting the server list, connecting, and disconnecting. The UI just calls these functions and doesn't have to know how the backend handles any of them.

## How does it mechanically achieve abstraction?

It's a Kotlin interface that lists the functions and properties every backend has to have. Each backend can do them its own way, but the rest of the app only ever goes through the interface, so it never has to care which backend it's using.

## What purpose does this abstraction serve in your larger program?

It means we can support different platforms without rewriting the whole app for each one. It also makes testing a lot easier, since we can use a fake backend instead of needing a real VPN connection every time we want to test something.

---

1 of 16 &nbsp;·&nbsp; [Next: Medium-scale architecture →]({{ '/development/architecture/' | relative_url }})
