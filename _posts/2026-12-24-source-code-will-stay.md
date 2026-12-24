---
layout: post
title: "Source Code Will Stay"
date: 2026-12-24
tags: [gutenberg-semantic, agents, source-code, diff, changelog, rollback, version-control]
level: general
description: "Hodges expects agents to produce executables with no source code. That removes three things: the diff that shows what changed, the changelog you can check against it, and the way back to the latest working version without losing everything after it."
---

Nick Hodges wrote in InfoWorld that source code will disappear: agents will produce executables directly, and you tell them what you need. He sees it as one more layer of abstraction, the way compilers hid assembly.

Source code will stay. A compiler hides assembly, but the thing you wrote is still there. Take that away and three things go with it.

## A Changelog Says, a Diff Shows

A changelog says what was meant: "layaway added to pending orders". A diff shows what changed, including the rounding rule nobody mentioned.

An agent without source can still write the changelog. There is just nothing to check it against. You can compare two executables byte for byte, and it tells a person next to nothing, because a one-line change can shift addresses all over the file. That leaves the author's word for its own work.

Source gives a second statement of the change that does not depend on what the author intended. The two can disagree, and the disagreement is the thing you want to find. Review needs the lines, history needs the reason, and the next agent needs both, or it undoes last week's fix.

## Back to the Latest Working Version

You can keep old binaries. When the new one breaks, install the previous one. That works, and it throws away everything that came after it: the two fixes and the feature that were fine go out with the one change that was not.

With source in version control the way back is narrower. Bisect finds the change that broke it, you revert that one, and the rest stays. The latest working version is the latest one, minus the mistake.

A specification doesn't replace this. Regenerating from last week's specification gives a new program, not last week's program. To go back you need the thing that ran, and to go back selectively you need the lines it was made of.

Lines, diffs and line numbers are a dumb wire between whoever writes and whatever runs. People read them, compilers read them, and any agent can take over from any other. Cut that wire and the exit goes with it.

---

*This post is part of the [Gutenberg/Semantic series](https://rinie.github.io/2026/05/14/gutenberg-vs-semantic/). Related: [The Last Item Is Not Special](https://rinie.github.io/2026/11/11/the-last-item-is-not-special/) on stable lines, [The 72-Hour Window, Measured](https://rinie.github.io/2026/11/06/the-72-hour-window-measured/) on the last known good version, and [Swappable Needs a Cheap Exit](https://rinie.github.io/2026/09/06/swappable-needs-a-cheap-exit/).*

Source: Nick Hodges, "No more source code", InfoWorld, December 23, 2026 (https://www.infoworld.com/article/4264517/no-more-source-code.html).
