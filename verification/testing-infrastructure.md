---
title: Testing Infrastructure
parent: Verification
nav_order: 2
permalink: /verification/testing-infrastructure/
---

# Testing Infrastructure
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Sample

The files for this are [`.github/workflows/sqrl-app-ci.yml`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/.github/workflows/sqrl-app-ci.yml#L10-L56), [`sqrl-app/build.gradle.kts`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-app/build.gradle.kts#L56-L79), and [`ContractTest.kt`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-app/src/test/kotlin/moe/sqrl/app/ipc/ContractTest.kt).

```yaml
on:
  push:
    branches: [main]
    paths:
      - "sqrl-app/**"
      - "sqrl-shared/**"
      - "sqrl-core/ipc/contract/**"          # the daemon's protocol
      - "sqrl-core/client/wgconf/testdata/**" # the shared config tests
  pull_request:
    paths: [ ...the same... ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v6   # Temurin 21
      - uses: gradle/actions/setup-gradle@v6
      # Includes ContractTest: every Kotlin IPC type and sample message
      # against sqrl-core's ipc/contract/ipc-contract.json.
      - name: Tests
        run: ./gradlew test
      - name: Upload test report
        if: failure()
```

The Gradle build reads the Go side's test files straight from where they live, so there aren't any copies that can get out of date:

```kotlin
// sqrl-core's test vectors, read where sqrl-core writes them
val coreVectors by tasks.registering(Sync::class) {
    from(core.resolve("ipc/contract/ipc-contract.json"))
    from(core.resolve("client/wgconf/testdata/vectors.json")) { rename { "wgconf-vectors.json" } }
}
```

## My contributions

The tests this runs are the app's tests, which go with my part of the project. The step that pulls in the Go side's files is what keeps my code and Leo's code in agreement, so it matters a lot to my side even though it touches his.

## How have you automated your tests so that they both take "1-click" to run and run automatically as part of build validation?

Every frontend test, including the UI tests, runs with one command, `./gradlew test` in `sqrl-app`. You can also hit the run button on the test folder in the IDE. The Compose UI tests run without opening a window, so there is no emulator or anything else to set up first. When I ran the whole suite for this portfolio, all 102 tests finished in under two minutes.

The tests also run automatically. On GitHub, `sqrl-app-ci.yml` runs that same command on every push to `main` and every pull request that changes the app, the shared code, or the two files that the app reads from the Go side. If something fails, it uploads the test report, so you can see which test broke without running everything again yourself. Our team's [rule before merging](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/docs/internal/TESTING.md#L25-L28) is to at least run the tests for whatever you touched.

## Describe a specific occurrence in which your testing infrastructure saved you and/or your team work.

The biggest way it saved me work was that I could build the whole app before the backend was ready. Our three parts were built separately, and connecting them all happened late. In fact, the night before the MVP presentation we were still spending hours getting the server running on AWS. If the app's tests had needed a real daemon and a real server, I couldn't have tested much of anything until then.

Instead, the app's tests run against [`FakeBackend`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/test/kotlin/moe/sqrl/app/vpn/FakeBackend.kt#L27-L40), which is a fake daemon that answers with the same results and error codes as the real one. This means that the whole time, I could build signing in, connecting, switching servers, and all of the error messages, and check them with `./gradlew test` without waiting on anyone. Also, since `ContractTest` checks the app's messages against Leo's protocol file on every run, the app and the daemon couldn't quietly drift apart while we worked on our own. If Leo changes a message, the app's tests fail and say which Kotlin type to fix, which is the team's written [process for protocol changes](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-core/README.md#L175-L191). Therefore, on the night before the MVP, all of our time could go into the server instead of the app.

---

[← Previous: Testing strategies]({{ '/verification/testing-strategies/' | relative_url }}) &nbsp;·&nbsp; 4 of 13 &nbsp;·&nbsp; [Next: Needfinding →]({{ '/design/needfinding/' | relative_url }})
