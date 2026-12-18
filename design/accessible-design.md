---
title: Accessible Design
parent: Design
nav_order: 6
permalink: /design/accessible-design/
---

# Accessible Design
{: .no_toc }

Advanced
{: .label .label-purple }

1. TOC
{:toc}

---

## Sample

The status is always written out, not only shown by color.

```kotlin
val (title, subtitle) = when (status) {
    ConnectionStatus.Connected ->
        "Connected" to (target?.let {
            "${it.label} · ${formatDuration(connectedSeconds)}"
        } ?: formatDuration(connectedSeconds))

    ConnectionStatus.Connecting ->
        "Connecting…" to "Establishing secure tunnel"

    ConnectionStatus.Disconnecting ->
        "Disconnecting…" to "Closing the tunnel"

    ConnectionStatus.Disconnected ->
        "Not connected" to "Press the button to connect"
}
```

Screen readers read the power button as "Connect" or "Disconnect".

```kotlin
Icon(
    Icons.Rounded.PowerSettingsNew,
    contentDescription = label,
    tint = accent,
    modifier = Modifier.size(40.dp)
)
```

## My contributions

I looked at how the app gets information across to users who can't rely only on what they see. It writes out each connection state in text, and the power button has a content description so screen readers can tell what it does.

## How does your design adhere to one or more of the principles of accessible design?

The app doesn't just use color to show whether the VPN is connected or not. It also shows text like "Connected," "Connecting," and "Not connected." The power button's content description changes depending on what it'll do, so someone using a screen reader knows if pressing it will connect or disconnect the VPN.

## How did you use validation tools (if at all) to ensure that your design was accessible?

The app uses Jetpack Compose's accessibility features, mainly contentDescription, to describe the things you can tap on. I'd also use TalkBack and Android Accessibility Scanner to check that screen readers read the buttons right and that someone could get around the app without having to see it.

---

[← Previous: User interface design]({{ '/design/ui-design/' | relative_url }}) &nbsp;·&nbsp; 13 of 18 &nbsp;·&nbsp; [Next: Infrastructure →]({{ '/engineering/infrastructure/' | relative_url }})
