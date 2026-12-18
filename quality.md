---
title: Quality
nav_order: 6
permalink: /quality/
---

# Quality
{: .no_toc }

Required for an A
{: .label .label-green }

1. TOC
{:toc}

---

## Sample

```kotlin
/**
 * Checks this app against the daemon's IPC contract, which is generated
 * from the daemon's Go types (sqrl-core ipc/contract/ipc-contract.json, which
 * the build puts on the test classpath as it is).
 *
 * Any drift, on either side, fails here: a command, error code, state or
 * field one side has and the other lacks, a field Kotlin requires that the
 * daemon may leave out, or a sample message the app can't send or read.
 */
class ContractTest {
    private val contract: JsonObject = run {
        val text = ContractTest::class.java.getResource("/ipc-contract.json")?.readText()
            ?: fail("ipc-contract.json missing from the test classpath (the coreVectors task copies it from ../sqrl-core)")

        Json.parseToJsonElement(text).jsonObject
    }
}
```

## In what ways does your codebase exemplify engineering excellence? Be as exhaustive as possible in your analysis.

One thing I think the codebase does really well is keeping the different parts of the app separate while still letting them work together. It also has automated UI tests, plus a contract test that checks that the Kotlin app and the Go daemon are following the same rules for talking to each other. That matters because even a small mismatch in a command, an error code, or a field could break things between the two. In general the project cares a lot about being easy to maintain, reusing code, and catching mistakes before they turn into bigger problems.

## In what ways does it fall short? How would you address these issues if given more time?

I think the project needs more testing against the real VPN daemon, since right now it mostly relies on fake backends. I'd also add more tests for things like the daemon shutting down out of nowhere, the network cutting out, and reconnecting after the connection drops. The other thing I'd add is more accessibility testing and more documentation, so it's easier for whoever works on it next to understand it and keep it running.

---

[← Previous: Collaboration]({{ '/engineering/collaboration/' | relative_url }}) &nbsp;·&nbsp; 16 of 16 &nbsp;·&nbsp; [Back to the competency list]({{ '/' | relative_url }})
