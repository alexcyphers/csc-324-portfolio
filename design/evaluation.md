---
title: Evaluation
parent: Design
nav_order: 4
permalink: /design/evaluation/
---

# Evaluation
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Artifacts

- The interactive prototype people tested on (see [Prototyping]({{ '/design/prototyping/' | relative_url }}))
- A heuristic evaluation using [Nielsen's 10 usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)

We scored each heuristic from 0 to 4, where 0 is no problem, 1 is cosmetic, 2 is minor, 3 is major, and 4 is a usability catastrophe.

| # | Heuristic | Score | Notes |
|:--|:--|:--:|:--|
| 1 | Visibility of system status | 0 | The button's color shows whether you're connected |
| 2 | Match with the real world | 0 | |
| 3 | User control and freedom | 0 | |
| 4 | Consistency and standards | 0 | |
| 5 | Error prevention | 0 | |
| 6 | Recognition rather than recall | 0 | |
| 7 | Flexibility and efficiency | 0 | |
| 8 | Minimalist design | 0 | |
| 9 | Help users recognize, diagnose and recover from errors | 4 | Nothing told you when the connection dropped, or why |
| 10 | Help and documentation | 2 | No help inside the app |

## My contributions

Jake ran the sessions with users, and my part came after. Almost everything the evaluation turned up was in the user interface, so the fixes in the last section are my code.

## What was the design of your user study to evaluate your artifact?

Jake had people do three tasks on the interactive prototype, which were connecting to a server, switching to a different server, and changing a setting. He watched where they hesitated, and afterward he talked with them about where they got stuck.

Separately, we went through the design with Nielsen's ten usability heuristics and gave each one a score from 0 to 4. Anything above 0 needed a fix.

## What were the results of this user study?

The main flow held up. Heuristics 1 through 8 all scored 0, and people connected and switched servers without trouble. The person Jake tested with said that ease of access mattered the most to them, and that having settings visible up front made the app more confusing for someone who only wants the simple features.

The big problem was heuristic 9, which got a 4, the worst score possible. If the connection broke, nothing told you, let alone why it broke or what to do about it. Help and documentation got a 2 because there wasn't any help inside the app.

## What were the main points of future development that you took away from this activity?

1. The first takeaway was to tell people when something goes wrong and what to do about it. This one score drove a lot of what I built afterward:
   - A [warning card](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/home/HomeScreen.kt#L375-L415) shows up on the home screen while you're connected if the server drops this device's key, stops answering, or your network is gone. It says what the problem is in plain words and gives you a way out ("Copy key" or "Disconnect").
   - A ["server hasn't answered" card](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/home/HomeScreen.kt#L295-L324) explains the two likely causes when the tunnel is up but nothing comes back.
   - A [banner](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/SqrlApp.kt#L223-L239) shows up when the VPN service isn't running. It says why, and usually how to start it.
   - Errors from the service get turned into normal sentences ([`VpnViewModel.kt` lines 1006-1017](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/vpn/VpnViewModel.kt#L1006-L1017)).
   - Later the team noticed that the warning blamed the server even when the problem was your own Wi-Fi being off. Now it says "No network connection" ([DESIGN.md §9.9](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/internal/DESIGN.md#L412-L434)).
2. The second was to keep the main screen simple and give settings their own tab. That is how the app is laid out now, with one button, one server card, and everything else under Settings.
3. The third was to add help, which we still haven't done. The closest thing is that most rows in Settings have a short line under the title explaining them, like "Needed for sqrl servers, not for your own tunnels."

![The warning card when the server no longer has this device's key]({{ '/assets/images/phone-warning.png' | relative_url }}){: width="280" }

---

[← Previous: Prototyping]({{ '/design/prototyping/' | relative_url }}) &nbsp;·&nbsp; 8 of 13 &nbsp;·&nbsp; [Next: User interface design →]({{ '/design/ui-design/' | relative_url }})
