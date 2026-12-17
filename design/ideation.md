---
title: Ideation
parent: Design
nav_order: 2
permalink: /design/ideation/
---

# Ideation
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Artifacts

- [Personas and the techniques we used](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/interviews/personas.md) (`docs/interviews/personas.md`: techniques on lines 1-4, personas on lines 6-41)
- [Feature list](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/features.md) (`docs/features.md`, lines 1-17)

Our three personas, shortened:

| Persona | Who | What they need |
|:--|:--|:--|
| The anti-geoblocker | International students, gamers, movie fans, travelers | Picking a region, getting around blocks, fast and reliable |
| The torrent user | Knows what they're doing and what they want | Port forwarding, kill switch, fast and reliable |
| The newbie | Doesn't really get VPNs, not great with computers | Easy UI, complicated stuff hidden, "1 click and it works" |

## My contributions

This was a group brainstorm, so the notes and personas in the repo belong to all of us. The gamers and international students in the anti-geoblocker persona came from my interview. Since I was building the user interface, the "simple UI" group of features is the one I ended up turning into actual screens.

## What techniques did you use to discover solutions to users' needs?

We used three brainstorming techniques:

- Brain writing, where everyone writes down ideas on their own first and then we share them, so that nobody's idea gets drowned out.
- Mind mapping.
- "World's worst idea," where you come up with the worst VPN you can think of and then flip each bad idea around. Two of our rules came out of this, which were no browsing logs and advanced features off by default.

Between the brainstorming and the interviews, we came up with three personas: the anti-geoblocker, the torrent user, and the newbie. Then we sorted our feature ideas into three groups, which were a simple UI, sane defaults, and advanced features. That split ended up shaping the app a lot, because the advanced group became its own section in Settings.

## From ideation, what are the must-have features/components of your project? Why are they must-haves?

1. The first must-have is connecting in one click with safe defaults. The newbie persona pointed here, and so did the interviewee who found Proton VPN confusing as a first-time user. If you need to understand WireGuard to connect, then the app fails for most of the people we talked to. In the app this became the big power button in the middle of the home screen.
2. The second is picking a server, on servers we run ourselves. Getting around blocks was the top reason people used a VPN, and streaming sites block known VPN servers. Running our own server that isn't on those lists is the whole point of the project, so the server picker and the AWS server were must-haves.
3. The third is live information about the connection. People want to see that the VPN is working and how fast it is. The home screen says the connection state in words, shows the server's health and load, and shows live download and upload speeds once you are connected. My interviewee also wanted a VPN with no lag for gaming, but making the connection itself faster got pushed back because of how hard it is technically.

Port forwarding and the kill switch came from the torrent user persona. We thought they were important, but they weren't must-haves for the first version. They are under Advanced in Settings so that they don't scare off beginners.

---

[← Previous: Needfinding]({{ '/design/needfinding/' | relative_url }}) &nbsp;·&nbsp; 6 of 13 &nbsp;·&nbsp; [Next: Prototyping →]({{ '/design/prototyping/' | relative_url }})
