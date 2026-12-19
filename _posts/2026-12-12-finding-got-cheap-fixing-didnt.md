---
layout: post
title: "Finding Got Cheap. Fixing Didn't."
date: 2026-12-12
tags: [gutenberg-semantic, move-fast, agents, security, patching, def-push, use-pull, cooldown]
level: general
description: "Agents find bugs faster than anyone can fix them. A finding is a push, a patch is a pull, and the maintainer's capacity sets the rate. Post 50 argued smooth beats fast; this is the same argument arriving from the security side."
---

Nick Hodges wrote in InfoWorld this week that "move fast and break things" has aged badly. His argument: coding agents read code much faster than people do, so they find bugs and security holes faster too, and shipping with known flaws because users will mostly not notice stops being a safe bet. His advice is to keep the speed and spend it on finding and fixing before shipping.

That is the argument of post 50, [You Actually Move Faster Without Breaking Things](https://rinie.github.io/2026/07/03/you-actually-move-faster/), reached through a different door. The part worth a separate note is the one Hodges mentions in passing: finding bugs is no longer the slow step.

## A Finding Is a Push

Anthropic's May 22 Glasswing update reports about 50 partners finding more than ten thousand high- or critical-severity vulnerabilities in the first month. Cloudflare reported 2,000 bugs, 400 of them high or critical. Mozilla found and fixed 271 in Firefox 150. The same update says progress used to be limited by finding vulnerabilities and is now limited by how fast they can be verified, disclosed and patched, and that its own pace of disclosure is still adding to an "already-overloaded security ecosystem".

In series terms, a bug report is Def-Push. The finder decides when a report arrives, how many arrive, and how they are shaped. The maintainer, who has a fixed number of hours, receives them. When finding costs a person a week, the push is throttled by the finder's effort and the maintainer keeps up. When finding costs a few tokens, nothing throttles the push except the maintainer's inbox, which is where Hodges' complaint about low-quality AI reports comes from: a push with no pull behind it.

The 90-day disclosure convention is the one place the pull side was written down. It gives the maintainer a window to fix before the finder publishes. That window was sized for human-speed finding.

## What the Consumer Can Pull

Post 121, [The 72-Hour Window, Measured](https://rinie.github.io/2026/11/06/the-72-hour-window-measured/), is the consumer's side of the same problem. Nothing installs until it is a week old, so someone else's finding has time to arrive before your build depends on it. If finding gets cheaper, that wait buys more than it did. If patching stays slow, the same cheap finding means more known-but-unpatched flaws sitting in the packages you pull. The gate stays useful in both cases. It is a bet on the finders reporting within the week, and I haven't measured that bet; it is reasoning, not data.

Two things in the column are not checked here. Hodges' guess that Facebook's codebase holds thousands or tens of thousands of bugs is his own estimate. And he describes the Glasswing result as 10,000 bugs with hundreds rated high or critical, while Anthropic's update says the ten thousand are themselves high- or critical-severity, with hundreds per partner. I went with Anthropic's wording.

The slogan still works if you read it at the maintainer's speed: move as fast as the fixes, and no faster than the reports you can absorb.

---

*This post is part of the [Gutenberg/Semantic series](https://rinie.github.io/2026/05/14/gutenberg-vs-semantic/). Related: [You Actually Move Faster Without Breaking Things](https://rinie.github.io/2026/07/03/you-actually-move-faster/) on smooth beating fast, and [The 72-Hour Window, Measured](https://rinie.github.io/2026/11/06/the-72-hour-window-measured/) on letting others find the problem first.*

Sources: Nick Hodges, "Moving fast and breaking things was a big mistake", InfoWorld, December 9, 2026 (https://www.infoworld.com/article/4258183/moving-fast-and-breaking-things-was-a-big-mistake.html). Anthropic, "Project Glasswing: An initial update", May 22, 2026 (https://www.anthropic.com/news/glasswing-initial-update).
