---
layout: post
title: "Objects Need a Collector. Pages Don't."
date: 2026-12-21
tags: [gutenberg-semantic, dotnet, csharp, rust, garbage-collection, malloc, aot, bun, pages]
level: technical
description: "Bun's ahead-of-time compiler cuts memory by dropping the JIT, not the collector. Microsoft's own rewrites picked Rust for who was nearby, not for C# being slow. The footprint difference left is the object graph: a collector has to trace it, and a page can simply be freed."
---

Two things landed the same weekend. Windows Latest reported that Microsoft's Copilot agent runtime was ported to Rust, while Scott Hanselman and David Fowler pointed out how much of Microsoft still runs on C#. And The New Stack reported that Bun 1.5 made ahead-of-time compilation stable, with memory figures that look like a verdict on managed runtimes.

Neither says what the headlines suggest.

## What the Numbers Measure

Stephen Toub prototyped the agent runtime in several languages and found C# with Native AOT and Rust "very much on par". He chose Rust because more people around GitHub know it. The memory drop in his test, 1,383MB to 126MB, came from a port that started as TypeScript, so the baseline was probably a JavaScript runtime, though the article doesn't name the comparison. It says little about C# versus Rust.

Bun's figures are the vendor's and one user's. Its own Express test shows memory under load 39% lower with AOT, and throughput after warm-up 11% to 20% lower. Albert Gao reports 83% less memory than Node.js 26 for a Hono app and warns that results depend on the workload. The article doesn't say the garbage collector goes away. What goes away is much of the JIT: the compiler, its profiling data and its tiers sitting in memory next to the program.

So a large part of a managed runtime's footprint is machinery, not code, and ahead-of-time compilation removes some of it. Native AOT in .NET does the same, and it also keeps the collector.

## The Object Graph

What is left is the object model. An object is an identity with a header, a type pointer and references to other objects. To free one, a collector has to find out whether anything still reaches it, which means tracing the graph. The runtime also holds back headroom so that tracing doesn't run on every allocation. That is a second page manager sitting above the operating system's, managing paragraphs where the OS manages pages, the same split as in [malloc() Is a Paragraph. The Page Is Someone Else's Problem.](https://rinie.github.io/2026/08/27/malloc-pages-versus-paragraphs/).

A page or an arena is flat bytes. You free it in one step and nothing looks inside it. A printer takes pages, not a graph of paragraphs.

The performance tools .NET itself offers are all pages: `Span<T>`, `ArrayPool`, `stackalloc` and structs. Code gets fast by stepping off the object graph onto flat memory, and the runtime does not hide that. It is the Gutenberg layer coming back through the semantic one.

Garbage collection is not a loss everywhere. Bump allocation and compaction can beat malloc on allocation speed and latency. The cost shows up in footprint, which is what decides an agent runtime or a command-line tool that starts a thousand times a day. For a server that runs for weeks, the trade can go the other way.

The earlier posts on this are [Wirth's Law Only Holds If You Recompile the Whole Iceberg](https://rinie.github.io/2026/08/06/wirths-law-beaten-by-android/), which put .NET with the log cabins, and [Frameworks Move the Seam: Even Trains Don't Demand a Wider Track](https://rinie.github.io/2026/07/06/frameworks-move-the-seam/). This one narrows the claim: C# isn't slow, and the object graph is what costs memory.

I left out ASP.NET memory behaviour. I know the usual causes but haven't checked them against a source, and one is needed before they go in a post.

---

*This post is part of the [Gutenberg/Semantic series](https://rinie.github.io/2026/05/14/gutenberg-vs-semantic/). Related: [malloc() Is a Paragraph. The Page Is Someone Else's Problem.](https://rinie.github.io/2026/08/27/malloc-pages-versus-paragraphs/) on two page managers, [Wirth's Law Only Holds If You Recompile the Whole Iceberg](https://rinie.github.io/2026/08/06/wirths-law-beaten-by-android/) on wasted hardware gains, and [Frameworks Move the Seam: Even Trains Don't Demand a Wider Track](https://rinie.github.io/2026/07/06/frameworks-move-the-seam/).*

Sources: Abhijith M B, Windows Latest, December 21, 2026 (https://www.windowslatest.com/2026/12/21/a-ton-of-the-planet-runs-c-counters-a-microsoft-vp-but-rust-gets-the-big-rewrites-and-teams-and-outlook-are-still-web-apps-on-windows/). Paul Sawers, The New Stack, December 20, 2026 (https://thenewstack.io/bun-javascript-aot-compiler/). The Bun and Copilot figures are the vendors' and individual users' own, not independent measurements.
