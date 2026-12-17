---
title: Process
parent: Engineering
nav_order: 3
permalink: /engineering/process/
---

# Process
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Evidence

- [CI workflows](https://github.com/grinnell-csc324-fall-2026/vpn/tree/04038b432b4d9eea11dd5a3584ae52340bbab7e7/.github/workflows): each part of the project has its own, and it only runs when that part's files change
- [Rule before merging](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/internal/TESTING.md#L25-L28), `TESTING.md` lines 25-28: "Before a merge, run at least `make test`, `make race`, the desktop tests and the Android engine and screen tests."
- [Learning schedule](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/schedule.md), `docs/schedule.md`: networking reading and videos for weeks 2 and 3
- [Design log](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/internal/DESIGN.md#L286-L291), `DESIGN.md` §9: every problem we found, what we did about it, and which test keeps it fixed

| Person | Part | Language |
|:--|:--|:--|
| Alex Cyphers (me) | App and UI (desktop and Android), AWS server | Kotlin |
| Leo Goldman | Backend: daemon, sign-in server, gateway | Go |
| Jake Brecknock | Database | SQLite, Python |

## What software engineering practices did your group employ to manage, distribute, and execute on their work?

We split the work up by component, so each person owned one part and its tests. I had the app and the server, Leo had the Go backend, and Jake had the database.

Where the parts meet, we wrote down how they talk to each other and tested against it. For example, the app and the daemon share a protocol file and a set of WireGuard test configs, which means that neither side could quietly break the other.

Work happened on branches and went into `main` through pull requests. CI ran the tests for whatever part changed, and the rule was to run the tests for anything you touched before you merged.

Early on we also read and watched networking material together on a weekly schedule, since none of us had built a VPN before. We also met in person to connect the parts and work through problems.

## In your estimation, how well did your group follow through on using these processes throughout the semester?

The technical practices held up the best. CI, pull requests, and the tests between the parts stayed in use the whole semester, and we kept adding to the design log as we found problems.

However, other things slipped:

- The weekly schedule stops after week 3, once everyone got busy actually building.
- We could have committed more often. A lot of the time we committed big batches at once after something finally worked, which made changes harder to review.
- At one point outdated code got merged into the main line, and we had to make a fresh branch to bring everything back together.

Overall, I would say we did well on the practices that were automatic and worse on the ones that needed us to remember to do them.

## What, if anything, got in the way of integrating these processes into your workflow?

The biggest thing was scheduling. Our three schedules almost never lined up, which made reviewing code together and answering each other's questions slow.

Splitting the work by component helped because each of us could keep working on our own. However, it also pushed the hardest part, which was connecting all of the pieces, toward the end. The night before the MVP presentation we spent hours together just getting the server working.

Setup problems also got in the way for me. Getting the app to build on my Windows laptop took a long time because of Microsoft Defender and some broken Gradle files (the [Infrastructure]({{ '/engineering/infrastructure/' | relative_url }}) page explains this more), and that was time I wasn't spending on the app or on reviewing anyone's code.

What helped was meeting in person as often as we could, and writing down the agreements between the parts as tests so that we didn't have to rely on remembering them.

---

[← Previous: Self-learning]({{ '/engineering/self-learning/' | relative_url }}) &nbsp;·&nbsp; 12 of 13 &nbsp;·&nbsp; [Next: Collaboration →]({{ '/engineering/collaboration/' | relative_url }})
