---
title: Collaboration
parent: Engineering
nav_order: 4
permalink: /engineering/collaboration/
---

# Collaboration
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Instance 1: Resolving a bug (database auth)

Link: [Issue #9: database auth](https://github.com/grinnell-csc324-fall-2026/vpn/issues/9)

### The work I did
{: .no_toc }

Signing in has to check your account against stored data, but the sign-in server and the database were built separately by different people. Issue #9 was about connecting Jake's database to Leo's Go backend, and the three of us worked on it together. My part was the app's end of signing in. The app checks that an account ID is in the right format before it sends anything, and it turns whatever the server answers into a message that a person can understand ([`VpnViewModel.kt` lines 1006-1017](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/ui/src/main/kotlin/moe/sqrl/app/vpn/VpnViewModel.kt#L1006-L1017)).

### Difficulties that required communication with my peers
{: .no_toc }

This bug touched all three of our parts at once. My app sends the account ID, Leo's Go sign-in server checks it, and Jake's database stores it. This means that none of us could fix it alone. We had to agree on what an account looks like at each step and which part does which check. For example, the app catches a badly formatted ID before it ever sends it ([`Model.kt` lines 101-111](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-shared/core/src/main/kotlin/moe/sqrl/app/vpn/Model.kt#L101-L111)), so the server only ever sees IDs in the right format.

### Collaboration difficulties and how we resolved them
{: .no_toc }

Each of us knew our own language but not really the others'. I don't know Go that well, Jake wasn't very familiar with Go either, and Leo had to understand how Jake was storing things. We worked through it in person by walking each other through our own parts, instead of trying to sort it out over messages.

---

## Instance 2: Filing a pull request (merging the app)

Link: [My pull requests](https://github.com/grinnell-csc324-fall-2026/vpn/pulls?q=is%3Apr+author%3Aalexcyphers)

### The work I did
{: .no_toc }

The app went into `main` through pull requests, the same way everyone's parts did. Opening one runs the app's whole test suite on GitHub, including `ContractTest`, which checks every message the app sends against Leo's protocol file. That way nothing of mine got merged if it didn't match what his daemon actually expects.

### Difficulties that required communication with my peers
{: .no_toc }

The app depends on the daemon, so before merging I had to check with Leo whenever his side had changed. If he had renamed a field or added an error code, then my side needed to change in the same pull request, or else the app would stop understanding the real daemon.

### Collaboration difficulties and how we resolved them
{: .no_toc }

My pull requests were too big. I tended to commit in large batches once something finally worked, so there was a lot for Leo and Jake to look at in one go, which made reviewing slow. It wasn't just me, since the whole team committed in big batches. Smaller pull requests, more often, would have made it a lot easier on everyone, and that is what I would do differently.

---

## Instance 3: Code review (server deployment)

Link: [Deploy guide, `DEPLOY.md`](https://github.com/grinnell-csc324-fall-2026/vpn/blob/04038b432b4d9eea11dd5a3584ae52340bbab7e7/sqrl-core/docs/DEPLOY.md#L97-L171)

### The work I did
{: .no_toc }

The night before our MVP presentation, the whole team spent several hours getting a working VPN server online. I set up the AWS EC2 server and opened its ports, and we went over Leo's server code together in person while we deployed it. My side of the review was the deploy side, which was what his gateway and sign-in server needed from the machine (ports, settings, and the certificate) and whether that matched what I had set up. It is still hosted there, and the app's tests use its address.

### Difficulties that required communication with my peers
{: .no_toc }

The server is where everyone's code comes together. I needed Leo to tell me which settings his gateway expected, and the other two needed me to tell them what was actually happening on the machine. Jake looked into hosting options before we settled on AWS, and he went over Leo's server code with us while we deployed.

### Collaboration difficulties and how we resolved them
{: .no_toc }

Some server problems just couldn't be solved by talking about them. When something failed, the only way to know whether it was the code, the settings, or AWS was to try things. Being in the same room made that a lot faster, since we could change something and test it together right away. Afterward the steps went into the deploy guide, so the next deploy doesn't depend on one of us remembering how we did it.

---

## Instance 4: Branch management and merge resolution

### The work I did
{: .no_toc }

At one point outdated code got merged, and the branches stopped matching each other. We made a fresh branch, brought everyone's current work into it, and merged that instead. My part was the app, which meant making sure the current version of the screens and view model was what went into the new branch, and running the app's tests on the result.

### Difficulties that required communication with my peers
{: .no_toc }

Nobody could tell which version of everything was the current one just by looking at their own part. We had to go through it together and agree on what was current for each piece before building the new branch.

### Collaboration difficulties and how we resolved them
{: .no_toc }

Before we fixed it, it was hard to tell whether a bug came from new code or old code, which made everyone's debugging slower. Making a fresh branch was faster than trying to untangle the bad merge. What I took from it is to merge smaller pieces more often, so that `main` never gets that far from what everyone actually has.

---

[← Previous: Process]({{ '/engineering/process/' | relative_url }}) &nbsp;·&nbsp; 13 of 13 &nbsp;·&nbsp; [Back to the competency list]({{ '/' | relative_url }})
