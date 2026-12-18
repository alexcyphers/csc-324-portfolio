---
title: Testing Technologies
parent: Verification
nav_order: 3
permalink: /verification/testing-technologies/
---

# Testing Technologies
{: .no_toc }

Advanced
{: .label .label-purple }

1. TOC
{:toc}

---

## Sample

sqrl-shared/ui/src/test/kotlin/moe/sqrl/app/ui/AppUiTest.kt, [lines 98-122](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/test/kotlin/moe/sqrl/app/ui/AppUiTest.kt#L98-L122)

```kotlin
@Test
fun signInThenConnect() {
    val fake = FakeBackend()
    val (vm, _) = launch(fake)
    waitForExact("Not connected")

    rule.onNodeWithTag("power").performClick()
    rule.waitUntil(5_000) { vm.signInOpen }
    rule.onNodeWithTag("signin").assertIsDisplayed()

    rule.onNodeWithTag("account-id").performTextInput("too-short")
    rule.onNodeWithTag("signin-submit").performClick()
    rule.onNodeWithTag("signin-error", useUnmergedTree = true).assertIsDisplayed()

    rule.runOnIdle { vm.closeSignIn() }
    rule.onNodeWithTag("power").performClick()
    rule.waitUntil(5_000) { vm.signInOpen }
    rule.onNodeWithTag("account-id").performTextInput(FakeBackend.VALID_ID)
    rule.onNodeWithTag("signin-submit").performClick()

    waitForExact("Connected")
    rule.onNodeWithText("us-east · ", substring = true).assertIsDisplayed()
    assertEquals("us-east", fake.connects.single().server)
}
```

## My contributions

I worked on the testing setup for the frontend and looked at how the app handles the different things a user might do. The tests run against a fake backend that pretends to be the VPN, so we can test the UI without actually connecting to a VPN server.

## What advanced testing tool or technology did you employ in your code?

I used Jetpack Compose UI testing along with Kotlin's testing framework. With these, a test can click buttons and type into fields from code, and then check that the app shows what it's supposed to.

## What did this tool/technology validate in your program?

This test goes through signing in and connecting from start to finish. It checks that the sign-in screen opens, that a bad account ID gets rejected, and that the app connects once a valid one is entered. After that it checks that the right server got picked and shows up on the screen.

## How effective was it in this task?

I think it worked well because it tests what a user would actually do instead of just checking functions one at a time. The fake backend also makes the test easy to run over and over, since it doesn't depend on a real VPN connection or on the network being up.

## In what contexts do you envision yourself utilizing this tool/technology in the future?

I'd use these again in any Android or Kotlin project, especially an app with a lot of screens and buttons. They're good for catching problems early and for making sure a change to the UI doesn't break something that already worked.

---

[← Previous: Testing infrastructure]({{ '/verification/testing-infrastructure/' | relative_url }}) &nbsp;·&nbsp; 6 of 16 &nbsp;·&nbsp; [Next: Needfinding →]({{ '/design/needfinding/' | relative_url }})
