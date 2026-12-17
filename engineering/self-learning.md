---
title: Self-learning
parent: Engineering
nav_order: 2
permalink: /engineering/self-learning/
---

# Self-learning
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Sample

**Tech tutorial:** Compose Multiplatform

The main idea my tutorial is built around is that you write the screens once, and each platform just gives them somewhere to draw. Here's what that looks like in our app. The whole UI is one function, `SqrlApp`, and the desktop app and the Android app both call it.

Desktop ([`Main.kt` lines 131-133](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-app/src/main/kotlin/moe/sqrl/app/Main.kt#L131-L133)):

```kotlin
CompositionLocalProvider(LocalPlatform provides platform) {
    SqrlTheme { SqrlApp(vpn, ui) }
}
```

Android ([`MainActivity.kt` lines 82-89](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-android/app/src/main/kotlin/moe/sqrl/android/MainActivity.kt#L82-L89)):

```kotlin
setContent {
    CompositionLocalProvider(LocalPlatform provides actions) {
        SqrlTheme {
            BackHandler(enabled = ui.canGoBack(vpn)) { ui.onEscape(vpn) }
            SqrlApp(vpn, ui)
        }
    }
}
```

The only real difference is the Back button, which only Android has.

## My contributions

The code on this page is from the app, which is my part of the project.

## Describe the technology that the tutorial addresses and how it fits into your project.

Compose Multiplatform is JetBrains' version of Jetpack Compose, Android's UI toolkit, that also runs on desktop. You build the UI out of Kotlin functions that describe what the screen should look like for the current state. When the state changes, Compose redraws whatever depends on it. You never go in and update a label or a color by hand.

It's what the whole sqrl app is built with. We needed a desktop app for Linux and an app for Android, and with Compose both use the same screens and the same view model from `sqrl-shared`. The desktop app is only about 560 lines on its own, and almost everything else is shared.

## Evaluate how useful the tool was in your work.

Really useful. The biggest strength is obvious: I wrote the UI once instead of twice. Writing the desktop and Android apps separately would've meant two UIs that slowly drift apart every time one of them changes.

The way it handles state was the other big win. The power button doesn't need any code to "turn green." It just reads the connection status, and when the view model changes the status, the button changes with it. That's a lot less to keep track of than updating each piece of the screen yourself whenever something happens. It also made testing easy, since Compose can draw the real screens in a test without a window, which is how all 27 UI tests work.

The weaknesses are mostly on the desktop side:

- Almost all the docs and examples online are for Android. When I needed something desktop-only, there was a lot less to go on.
- Small things desktop users expect aren't there by default. For example, a clickable thing doesn't show the hand cursor when you hover over it, so I wrote my own version of `clickable` that does ([`Screen.kt` lines 46-54](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/screen/Screen.kt#L46-L54)).
- The Gradle setup is heavy. There are a lot of plugins and versions that all have to line up, and when the build breaks it can be hard to tell why (see [Infrastructure]({{ '/engineering/infrastructure/' | relative_url }})).

## Identify one sticking point to using this technology that your team should know about, and how you resolved it.

Compose Multiplatform shares the UI, but not everything the UI needs. Things like opening a file picker, scanning a QR code with the camera, opening Android's VPN settings, or drawing the desktop window's title bar only exist on one platform, and you can't call them from the shared code. The easy way out is to put "if Android" checks all over the screens, and then you don't really have one UI anymore.

What I did instead was put everything the screens need from the platform into one class, [`PlatformActions`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/Platform.kt#L22-L54). Each app fills it in when it starts and hands it down to every screen (that's the `LocalPlatform provides ...` line in both samples above). If a platform doesn't have something, that action is just `null`, and the button for it doesn't show up.

```kotlin
class PlatformActions(
    /** Asks for a WireGuard config file and imports it. */
    val importFile: () -> Unit = {},
    /** Opens the camera to scan a QR code: a WireGuard config or a sqrl invite. */
    val scanQr: (() -> Unit)? = null,
    /** The system's VPN settings (Android's Always-on VPN, its kill switch); null: the platform's kill switch isn't available. */
    val openVpnSettings: (() -> Unit)? = null,
    // ...
)
```

So the "Scan QR code" button only appears on Android, and the screens themselves never check which platform they're on. For the team, the rule is: if only one platform can do it, it goes in `PlatformActions`, not in a screen.

---

[← Previous: Infrastructure]({{ '/engineering/infrastructure/' | relative_url }}) &nbsp;·&nbsp; 11 of 13 &nbsp;·&nbsp; [Next: Process →]({{ '/engineering/process/' | relative_url }})
