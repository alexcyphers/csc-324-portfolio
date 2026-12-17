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

My sample is the `VpnBackend` interface: [`sqrl-shared/core/src/main/kotlin/moe/sqrl/app/vpn/VpnBackend.kt`, lines 14-60](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/core/src/main/kotlin/moe/sqrl/app/vpn/VpnBackend.kt#L14-L60).

```kotlin
/** The link between this app and the client daemon. */
sealed interface DaemonLink {
    data object Connecting : DaemonLink
    data class Up(val state: State) : DaemonLink
    data class Down(val reason: String, val hint: String? = null) : DaemonLink
}

interface VpnBackend {
    val link: StateFlow<DaemonLink>
    fun start(scope: CoroutineScope)
    suspend fun status(): State
    suspend fun login(accountId: String): LoginResult
    suspend fun servers(): List<ApiServer>
    suspend fun connect(params: ConnectParams): State
    suspend fun disconnect(): State
    suspend fun ports(): PortsResult
    // ... 15 calls in all, one for each daemon command
}
```

There are three versions of it, and the view model uses whichever one it's handed:

| Implementation | Used in | What it does |
|:---|:---|:---|
| [`DaemonBackend`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-app/src/main/kotlin/moe/sqrl/app/vpn/DaemonBackend.kt#L51-L83) | Desktop app | Sends each call as JSON over the root daemon's Unix socket, and reconnects by itself |
| [`SqrlEngine`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-android/core/src/main/kotlin/moe/sqrl/app/engine/SqrlEngine.kt#L56-L111) | Android app | Runs the daemon's logic inside the app |
| [`FakeBackend`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/test/kotlin/moe/sqrl/app/vpn/FakeBackend.kt#L27-L40) | Tests | A pretend daemon in memory that follows the real one's rules and error codes |

```kotlin
// VpnViewModel.kt, line 45: the view model only ever sees the interface
class VpnViewModel(
    private val backend: VpnBackend,
    private val store: LocalStore,
    private val scope: CoroutineScope,
```

The desktop app plugs in the real one at [`Main.kt` line 87](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-app/src/main/kotlin/moe/sqrl/app/Main.kt#L87), and Android does it at [`SqrlApplication.kt` line 48](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-android/app/src/main/kotlin/moe/sqrl/android/SqrlApplication.kt#L48).

## My contributions

I was the app and UI person, so this interface, the view model that uses it (`VpnViewModel.kt`), and the screens on top of that are my part. The Go daemon that `DaemonBackend` talks to is Leo's.

## What functionality does your code sample abstract away?

It hides where the VPN is actually running.

On Linux the real work happens in a separate program, the daemon, which runs as root. The app talks to it over a Unix socket. On Android there's no daemon, so the same logic runs inside the app. In the tests it's a fake. The screens and the view model don't know which one they have and don't need to. They call things like `connect()` or `servers()` and either get a result back or get an `IpcException` with an error code.

## How does it mechanically achieve abstraction?

It's a Kotlin interface with one `suspend` function for each daemon command, plus a `StateFlow<DaemonLink>` that says whether the backend can be reached right now. `DaemonLink` is a sealed interface with three cases (`Connecting`, `Up`, and `Down`), so the compiler forces the UI to handle all three. `Down` also comes with a reason and a hint that the app shows to the user as-is.

`VpnViewModel` gets its backend through its constructor, so switching which one it uses is a one-line change in `Main.kt` or `SqrlApplication.kt`. Anything messy stays inside the implementation. For example, if the daemon goes away, `DaemonBackend` keeps trying to reconnect on its own, waiting 500 ms at first and up to 5 s between tries. Nothing above it has to deal with that.

## What purpose does this abstraction serve in your larger program?

Mainly, it's why I only had to write the UI once. The desktop app and the Android app use the exact same screens and view model, with no "if Android" checks, because the only thing that changes is which backend gets passed in. The few things that really are different, like the QR scanner or the file picker, go through one small class, `PlatformActions`, that each app fills in when it starts.

It also meant I could test the whole frontend without a root daemon or a real server. All 29 view model tests and all 27 UI tests run against `FakeBackend`. The team's internal docs give the same reasons for it ([`INTERFACES.md` §8](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/internal/INTERFACES.md#L111-L127)).

---

1 of 13 &nbsp;·&nbsp; [Next: Medium-scale architecture →]({{ '/development/architecture/' | relative_url }})
