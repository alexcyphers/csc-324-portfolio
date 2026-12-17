---
title: Needfinding
parent: Design
nav_order: 1
permalink: /design/needfinding/
---

# Needfinding
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Artifacts

- [Interview guide](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/interviews/interview.md): the six questions we all used
- Interview transcripts: [SJ](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/interviews/SJInterview.txt) (mine), [JB](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/interviews/JB%20interview.txt), [MWP](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/interviews/MWP%20interview.txt)

```text
1. How's downloading a VPN
2. What were the bad parts?
3. What were the good parts?
4. Do you know how it works?
5. How often do you use?
6. Do you want any more/what do you wish for?
```

## My contributions

We each did one interview using the same questions. Mine was SJ, a student from South Korea who had used a VPN back home. That's the interview where gaming came up.

## What techniques did you employ to discover users' needs?

We did interviews with three students who had used a VPN before. We kept the guide short and had it walk through the whole experience: getting a VPN set up, what was bad about it, what was good, whether they actually knew how it works, how often they use one, and what they wished it did.

We didn't stick to the script word for word. In my interview I changed the wording a little so it flowed better, like asking "When, why, and how often do you use a VPN?" instead of just how often. The most useful answer I got came from the last question, when I asked if they wanted any other features and they started talking about gaming.

The main thing we were going for was figuring out how to make a VPN as simple as possible, with defaults that are safe without the user having to think about them.

## What did you learn about users' needs from this process that you did not know beforehand?

- **Gaming.** The student I interviewed used a VPN in South Korea two or three times a week to get to research material that was blocked there. When I asked what else they'd want, they said a lot of Korean gamers use VPNs to play on American servers, and they complain about lag. A VPN that didn't add lag "would be pretty popular." None of us had thought about gaming before that. It's a big reason we cared about speed, and why the app shows how busy each server is and your live speeds once you're connected.
- **Paying is a dealbreaker.** My interviewee said they were "very repulsed by the idea of downloading a VPN because they all make you pay money." They liked ExpressVPN because it was fast and easy, and the only complaint was the price. Another person hit a paywall on Proton VPN and found it "confusing to use as a first time user."
- **VPNs getting blocked.** One person kept turning his VPN off because streaming sites block known VPN servers. When we asked about a server that isn't on those lists, he called it "a game changer." That's a big part of why running our own server ended up at the center of the project.
- **Most people only kind of know what a VPN does.** Answers to "do you know how it works?" were mostly along the lines of "it makes it seem like your computer's in a different location." So the app can't expect people to understand WireGuard or keys just to get started.
- **Torrenting**, which needs port forwarding. That one came from a different interview and turned into the torrent user persona.

---

[← Previous: Testing infrastructure]({{ '/verification/testing-infrastructure/' | relative_url }}) &nbsp;·&nbsp; 5 of 13 &nbsp;·&nbsp; [Next: Ideation →]({{ '/design/ideation/' | relative_url }})
