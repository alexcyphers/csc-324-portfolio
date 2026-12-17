---
title: Testing Strategies
parent: Verification
nav_order: 1
permalink: /verification/testing-strategies/
---

# Testing Strategies
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Sample

The component I'm looking at is the frontend: the view model ([`VpnViewModel.kt`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/vpn/VpnViewModel.kt)) and the screens ([`sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/`](https://github.com/grinnell-csc324-fall-2026/vpn/tree/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui)).

The tests are in [`sqrl-shared/ui/src/test/kotlin/moe/sqrl/app/`](https://github.com/grinnell-csc324-fall-2026/vpn/tree/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/test/kotlin/moe/sqrl/app) (view model and UI tests), plus [`sqrl-shared/core/src/test/`](https://github.com/grinnell-csc324-fall-2026/vpn/tree/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/core/src/test/kotlin/moe/sqrl/app) and [`sqrl-app/src/test/`](https://github.com/grinnell-csc324-fall-2026/vpn/tree/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-app/src/test/kotlin/moe/sqrl/app).

Our Gradle build doesn't have a coverage tool, so to get these numbers I added the JaCoCo plugin on my own machine (I didn't commit it) and ran the whole desktop test suite once. That is 102 tests. 97 passed and 1 was skipped, which was the live daemon test that needs a real daemon running. The other 4 only failed because I ran them on Windows, where Java can't set Linux-style "owner only" file permissions, and those storage tests check for that. They pass on Linux and in CI.

| File | Lines covered | Branches covered |
|:-----|-------------:|----------------:|
| The whole app (sqrl-app + sqrl-shared) | 87.1% (2799 / 3212) | 57.0% (2267 / 3977) |
| `VpnViewModel.kt` (view model) | 90.3% (533 / 590) | 62.7% |
| `SqrlApp.kt` (app shell, dialogs, banners) | 99.4% | 68.0% |
| `SettingsScreen.kt` | 95.3% | 70.8% |
| `PowerButton.kt` | 98.0% | 76.0% |
| `HomeScreen.kt` | 86.2% | 61.3% |
| `WorldMap.kt` | 82.4% | 53.5% |
| `ServerPicker.kt` | 64.1% | 37.3% |
| `SignInDialog.kt` / `AuthServerDialog.kt` / `TunnelDialogs.kt` | 93.6% / 95.5% / 96.5% | 55-63% |
| `Model.kt`, `WgConfig.kt`, `NewTunnel.kt` (input rules and parsing) | 97.0%, 97.3%, 100% | 83%, 71%, 90% |
| `IpcClient.kt` (socket protocol) | 96.0% | 71.2% |
| `DaemonBackend.kt`, `Main.kt` (real daemon, window setup) | 0% | 0% |

## My contributions

The frontend tests go with the frontend I built, which means the view model tests, the UI tests, and the `FakeBackend` they run against. The coverage run above is new, and I did it for this portfolio.

## According to code coverage tools, what aspects of this component are covered with tests?

According to JaCoCo, 87% of the app's lines run during the tests, and the parts that the app depends on most are covered the best. The view model is at 90%. This covers signing in, loading servers, connecting and disconnecting, switching servers, importing and creating tunnels, port forwarding, and turning every daemon error code into a message. The screen files are between 82% and 99%, except for the server picker at 64%, and the input rules (account IDs, WireGuard configs, and new tunnels) are at 97-100%.

Branch coverage is lower, at 57%. However, part of that is because the Kotlin compiler plugins generate branches that no test would ever take. For example, `Protocol.kt` has 94% line coverage but only 25% branch coverage, and almost all of the missing branches are in generated serializer code.

## What kinds of tests are they?

There are four kinds of tests:

- The view model unit tests are 29 `VpnViewModelTest` tests that run the view model against `FakeBackend` inside `runTest`, which uses fake time. This means that a rule like "warn if there's no handshake after 15 seconds" gets tested instantly instead of actually waiting ([`noHandshakeIsPointedOutAfterAWhile`, line 719](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/test/kotlin/moe/sqrl/app/vpn/VpnViewModelTest.kt#L719)).
- The UI tests are 16 `AppUiTest` tests at the desktop window size (440x740 dp) and 11 `PhoneUiTest` tests at a phone size (412x760 dp). They draw the real screens and click through them like a user would, for example in [`signInThenConnect`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/test/kotlin/moe/sqrl/app/ui/AppUiTest.kt#L98-L122).
- The contract tests check the app against the Go side. `ContractTest` checks every Kotlin message type against the Go daemon's `ipc-contract.json`, and `WgConfigTest` checks our config parser against the same 57 test configs that the Go parser uses.
- The protocol tests (`IpcClientTest`, 6 tests) run the real socket client against a scripted fake daemon.

## For code that is not covered by tests, why did you not cover them?

- `DaemonBackend.kt` and `Main.kt` are at 0% because they need a real root daemon on Linux and a real window. The only test that covers them is `LiveDaemonTest`, which runs when `SQRL_LIVE_SOCKET` points at a running daemon and skips otherwise. The protocol code under them (`IpcClient.kt`) is at 96%, so what is left there is mostly wiring.
- The keyboard shortcuts never run. The Escape and Enter handlers in [`Dialog.kt` (lines 68-75 and 124-131)](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/screen/Dialog.kt#L68-L75) and `SignInDialog.kt` aren't covered because the tests click buttons instead of pressing keys. This is a real gap, since keyboard use matters for accessibility, so I would add tests that press keys.
- `ServerPicker.kt` is only at 64%. No UI test picks a sqrl server from the list, confirms deleting a tunnel, or opens the status URL dialog (lines 296-358). The view model functions behind those are tested, but the picker's own rows aren't, so this is the first file I would add tests for.
- One card on the home screen, the "server hasn't answered" card, is never drawn in a UI test (lines 296-324), even though the view model rule behind it is tested.
- The map's zoom isn't actually tested. Coverage showed that the zoom code in [`WorldMap.kt` (lines 113-124)](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/ui/home/WorldMap.kt#L113-L124) never runs, even though a test called [`pinchingZoomsTheMap`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/test/kotlin/moe/sqrl/app/ui/PhoneUiTest.kt#L301-L324) passes. So how does a test about zooming pass if the zoom code never runs? I dug into it and found that the test pinches right in the middle of the map, which is where the power button is. Therefore the button gets the touches and the map never does. The test only passes because it compares screenshots, and the button looks different while it is being pressed. In other words, this gap wasn't on purpose, and the fix is to pinch off to the side of the button.

---

[← Previous: Medium-scale architecture]({{ '/development/architecture/' | relative_url }}) &nbsp;·&nbsp; 3 of 13 &nbsp;·&nbsp; [Next: Testing infrastructure →]({{ '/verification/testing-infrastructure/' | relative_url }})
