---
title: Infrastructure
parent: Engineering
nav_order: 1
permalink: /engineering/infrastructure/
---

# Infrastructure
{: .no_toc }

Required
{: .label .label-blue }

1. TOC
{:toc}

---

## Tools

| Tool | What I used it for |
|:-----|:---------------------|
| Android Studio | Writing and running the Kotlin app and its tests |
| Gradle 8.14 | Building and testing the app, and packaging it as a `.deb` and an AppImage |
| Compose Multiplatform | One set of UI code for both the desktop and Android apps |
| Git and GitHub | Version control, branches, pull requests, and issues |
| GitHub Actions (5 workflows) | Tests on every push and PR for the app, Android, the Go code, and the database. Fuzzing every night. Release builds from a version tag. |
| AWS EC2 | The server our sign-in server and gateway run on |
| JaCoCo | Measuring the app's test coverage (for this portfolio) |

The [CI workflows](https://github.com/grinnell-csc324-fall-2026/vpn/tree/04038b432b4d9eea11dd5a3584ae52340bbab7e7/.github/workflows) are `sqrl-app-ci.yml`, `sqrl-android-ci.yml`, `sqrl-core-ci.yml` (which also does the nightly fuzzing), `database-schema.yml`, and `release.yml`.

## What development tools did you use throughout the process to help write code and automate the build/deployment process?

I wrote the app in Kotlin in Android Studio and built it with Gradle. Gradle also packages the desktop app as a `.deb` and an AppImage, which means one command gets you something you can install. The user interface is built with Compose Multiplatform, and that is why the desktop and Android apps can share all of their screens.

GitHub Actions runs the app's tests on every push and pull request. One step in the app's build pulls in the Go side's shared test files first, so if a change on either side breaks the other, it fails in the same pull request. Pushing a version tag makes `release.yml` build everything and test-install the daemon package.

For the server, I set up an EC2 instance on AWS, opened the ports the gateway needs, copied Leo's programs over, and ran them as services. That part is still manual. The release workflow builds the server package, but it doesn't deploy it anywhere.

## What is one specific problem you encountered while writing code, and how did your tools help or hinder your ability to address it?

The worst problem I had wasn't a bug in the code. It was getting the app to build and run on my laptop in the first place. I'm on Windows, and Microsoft Defender kept getting in the way of Gradle. Defender scans files as they are written, and Gradle writes a lot of files every time it builds. Because of this, builds got really slow and then started failing, and on top of that some of the Gradle files got messed up. Once that happened, even builds that should have worked kept failing, because Gradle kept reusing the broken files. It took me a long time to fix.

The tools mostly made it harder. All of the errors came from Gradle, so for a while I thought something was wrong with our build setup, and nothing ever mentioned Defender. Also, Gradle's cache, which is normally what makes it fast, is the same thing that kept the broken files around between builds. In other words, the feature that is supposed to save time is what made the problem last.

What finally fixed it was adding the project folder and Gradle's folder to Defender's exclusions, and then clearing out the broken Gradle files so that it would download and rebuild everything fresh. After that, `./gradlew test` was a quick way to make sure everything really worked again, since it builds the app and runs every test in one go.

---

[← Previous: User interface design]({{ '/design/ui-design/' | relative_url }}) &nbsp;·&nbsp; 10 of 13 &nbsp;·&nbsp; [Next: Self-learning →]({{ '/engineering/self-learning/' | relative_url }})
