---
title: User Interface Design
parent: Design
nav_order: 5
permalink: /design/ui-design/
---

# User Interface Design
{: .no_toc }

Advanced
{: .label .label-purple }

1. TOC
{:toc}

---

## Sample

My sample is the home screen and the Settings tab, which the desktop and Android apps share:

- [`PowerButton.kt` lines 40-94](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/home/PowerButton.kt#L40-L94): the connect button
- [`HomeScreen.kt` lines 68-183](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/home/HomeScreen.kt#L68-L183): the map, status, server card, and warnings
- [`SettingsScreen.kt` lines 149-222](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/settings/SettingsScreen.kt#L149-L222): the general and advanced settings

| Not connected | Connected | Settings |
|:--:|:--:|:--:|
| ![Home screen, not connected]({{ '/assets/images/app-home.png' | relative_url }}){: width="240" } | ![Home screen, connected]({{ '/assets/images/app-connected.png' | relative_url }}){: width="240" } | ![Settings tab]({{ '/assets/images/app-settings.png' | relative_url }}){: width="240" } |

These are the same screens at phone size, the way the Android app lays them out:

| Home | Settings |
|:--:|:--:|
| ![Home screen at phone size]({{ '/assets/images/phone-home.png' | relative_url }}){: width="220" } | ![Settings at phone size]({{ '/assets/images/phone-ports.png' | relative_url }}){: width="220" } |

```kotlin
val label = when (status) {
    ConnectionStatus.Disconnected -> "Connect"
    ConnectionStatus.Disconnecting -> "Disconnecting"
    else -> "Disconnect"
}
...
.clickableHand(
    enabled = status != ConnectionStatus.Disconnecting,
    onClickLabel = label,
    role = Role.Button,
    onClick = onClick,
),
```

## My contributions

I designed and built these screens in Kotlin with Compose Multiplatform. I started from the team's prototype and from what we learned in the evaluation. The same code runs in both the desktop app and the Android app.

## How does your design adhere to UI guidelines specific to your domain (e.g., Android design guidelines)?

The app follows Material 3, which is Android's design system and what Compose is built around. It uses Material's components (Scaffold, Switch, text fields, and icons) with our own colors plugged into a Material dark color scheme ([`Theme.kt` lines 40-56](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/theme/Theme.kt#L40-L56)). The main controls are at least Material's 48 dp touch size, and the text also passes the contrast guidelines. I checked the text colors against the backgrounds they sit on. Normal text is about 17:1, and even the dimmest gray text is 4.67:1, which is above the 4.5:1 minimum.

It also follows Android's rules for VPN apps. On Android, only the system itself can block all traffic when a VPN drops. So instead of putting in a fake kill switch toggle, that row sends you to Android's Always-on VPN setting and tells you which two switches to turn on ([`SettingsScreen.kt` lines 177-189](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/settings/SettingsScreen.kt#L177-L189)). There is also a Quick Settings tile so that you can connect from the notification shade.

On desktop, it acts like a desktop app. You get a hand cursor over anything clickable, Escape closes dialogs, and Enter submits them.

## How does your design adhere to one or more of the principles of interaction design discussed in class?

I will use Norman's principles of interaction design.

- The power button gives feedback right away. When you press it, the ring goes amber, a spinning arc goes around it, and the status says "Connecting…". The view model shows "Connecting" the moment you click, before the VPN service has even answered ([`VpnViewModel.kt` lines 59-62](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/vpn/VpnViewModel.kt#L59-L62)), so a click never feels ignored.
- Visibility shows up in how the app handles unfinished features. Features we don't support yet (connecting to the fastest server, the Linux kill switch, and server pins on the map) are shown greyed out with "Not available yet" instead of being hidden ([`Screen.kt` lines 118-157](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/screen/Screen.kt#L118-L157)). The connection state is also always written out in words under the button.
- There are constraints on what you can do. You can't press the button while it is disconnecting. Also, if you press Connect before signing in, it opens the sign-in box instead of just failing, and once you sign in it finishes connecting by itself.
- Error prevention is built into anything you can't undo. Deleting a tunnel or replacing this device's key turns the button into "Delete / Keep" or "Cancel / Regenerate" right where you clicked ([`ServerPicker.kt` lines 182-186](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/home/ServerPicker.kt#L182-L186)), so one accidental click can't delete anything.

## What alternative designs did you consider, and why did the current design prevail?

The first alternative was putting the settings on the main screen instead of in their own tab. In the prototype the settings were visible from the main screen, and in testing that confused people who just wanted to connect. Moving them into a Settings tab means that the home screen only has what everyone needs, which is one button and one server card. The torrent user can still find port forwarding one tap away under Advanced.

The second was hiding unfinished features instead of showing them disabled. Hiding them would have made the screen look cleaner. However, that goes against visibility, because someone who needs a kill switch would assume we don't have one and never will. A greyed-out row tells them it is coming, and on Android that same row turns into a working link to the system's kill switch.

The third was Material's labeled navigation bar instead of two floating icons. The standard bar has text labels, which makes it easier to tell what each tab is. I went with two floating icons instead ([`Nav.kt` lines 52-80](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/nav/Nav.kt#L52-L80)) because the home screen is mostly map, and a full bar took space away from it. With only two tabs, a house and a sliders icon, I figured the icons were clear enough, and screen readers still read them as "Home" and "Settings." If we ever add a third tab, I would switch to the labeled bar.

---

[← Previous: Evaluation]({{ '/design/evaluation/' | relative_url }}) &nbsp;·&nbsp; 9 of 13 &nbsp;·&nbsp; [Next: Infrastructure →]({{ '/engineering/infrastructure/' | relative_url }})
