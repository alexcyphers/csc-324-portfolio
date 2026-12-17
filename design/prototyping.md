---
title: Prototyping
parent: Design
nav_order: 3
permalink: /design/prototyping/
---

# Prototyping
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Artifacts

- An interactive prototype of the sqrl app, which was a clickable model people could try in a browser. Jake's portfolio [links to it on his Prototyping page](https://jakebrecknock.com/sqrl-vpn/competencies/required/design/prototyping/).
- A paper model of the screens that we kept for ourselves to sketch changes on

The prototype made it into the real code. The database's server locations are "the same nine as the app mockup" ([`0002_seed_locations.sql`, line 1](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/database/migrations/0002_seed_locations.sql#L1)), and the screens I built kept its two main ideas:

![The finished home screen]({{ '/assets/images/app-home.png' | relative_url }}){: width="300" }
![The finished settings tab]({{ '/assets/images/app-settings.png' | relative_url }}){: width="300" }

## My contributions

We made the prototype as a team, before there was any real app. My part came after that, when I took what we learned from it and built the real screens in Compose. Those are the two screenshots above.

## What design questions did you intend to answer with your prototype(s)?

We had two main questions:

1. What should connecting look like, so that someone who has never used a VPN can turn it on without help?
2. Where should the settings go, and how much of them should a casual user see? The torrent user wants port forwarding and a kill switch, but the newbie would probably get scared off by them.

## How did you design your prototype(s) and subsequent user studies to address these questions?

We made a clickable model of the whole app (the home screen with a map, the server list, and settings), so that people could actually click through it instead of us describing it. We also made a paper version for ourselves, since it was faster to argue over a sketch than to keep changing the clickable one.

Then Jake had people try a few simple tasks on the interactive version, which were connecting to a server, switching to a different server, and changing a setting. Afterward he asked them where they got stuck. The [Evaluation]({{ '/design/evaluation/' | relative_url }}) page has more on that.

## What answers to your design questions did your efforts reveal?

- For connecting, one big button in the middle of the screen was the clearest way to do it. People went right for it, so it stayed as the main control. In the real app that is the 124 dp [power button](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/home/PowerButton.kt#L40-L94) on top of the map.
- For settings, we learned that they needed their own tab. When they were out on the main screen, they confused people who only wanted to connect. Therefore the app has exactly two tabs, Home and Settings ([`Nav.kt` lines 31-34](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/nav/Nav.kt#L31-L34)), and the advanced settings have their own Advanced section inside Settings.

---

[← Previous: Ideation]({{ '/design/ideation/' | relative_url }}) &nbsp;·&nbsp; 7 of 13 &nbsp;·&nbsp; [Next: Evaluation →]({{ '/design/evaluation/' | relative_url }})
