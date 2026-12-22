---
layout: post
title: "Swap the Page Manager. Then Measure."
date: 2026-12-23
tags: [gutenberg-semantic, rust, dotnet, java, malloc, jemalloc, mimalloc, garbage-collection, memory]
level: technical
description: "The same Rust service idles at 40 MiB or 344 MiB depending on the allocator. Java and .NET let you pick a collector. Every runtime has a page manager under it: the useful questions are whether you can change it and whether you measured."
---

[Objects Need a Collector. Pages Don't.](https://rinie.github.io/2026/12/21/objects-need-a-collector-pages-dont/) put the memory cost on the object graph. That is half the story. Rust has no collector, and its footprint can still differ by almost a factor of nine.

## Same Language, Three Allocators

Sergey Vilgelm measured a bursty service on Kubernetes, built for Linux with musl, and looked at memory while it sat idle:

| Allocator | amd64 | arm64 |
|---|---|---|
| jemalloc (decay 0) | 39.6 MiB | 86.3 MiB |
| musl default | 167.1 MiB | 190.1 MiB |
| mimalloc v3 | 343.8 MiB | 547.2 MiB |

For his desktop space sim on macOS he still picked mimalloc. It ran world generation 13.6% faster than the system allocator for about 6.5 MiB more peak memory, and it builds on Windows, where jemalloc does not support MSVC.

Both conclusions are right. There is no best allocator, only one that fits a workload. These are one developer's tests, and the jemalloc row is a tuned setting.

Nothing leaked in any of those rows. The difference is what each page manager holds on to after the program has let go. The borrow checker proves that memory is freed correctly. It says nothing about when the operating system gets it back.

## Who Lets You Choose

In Rust the allocator is one declaration in the program. `malloc` and `free` are a narrow enough interface that whatever sits behind them can be replaced.

Java and .NET have a page manager too, with a collector on top. Java offers several collectors, chosen with a command-line flag: Serial, Parallel, G1 and ZGC among them. .NET has workstation and server modes and settings that cap or conserve the heap. Those are real choices, and they are choices among the runtime's own managers. Native memory underneath still goes through an allocator, which is why some Java and .NET services load jemalloc for that part.

What differs more is how much flat memory the language hands you. .NET has had `struct` from the start and has `Span<T>` and `ArrayPool`. Java's value objects arrive as a preview in JDK 28, due in March 2027, and layout stays the JVM's decision. A page you fill yourself is a page the collector has less to do with.

## Measure the Idle Line

Memory bloat gets missed because nothing fails. The service answers, the tests pass and the container limit is generous. A benchmark that reports throughput and latency will not show a process that sits on several hundred megabytes between bursts.

So measure resident memory after the burst, not only during it, on the platform you ship. Then swap the page manager and measure again. It is about the cheapest experiment there is, and like any [swappable part](https://rinie.github.io/2026/09/06/swappable-needs-a-cheap-exit/), it only counts if you have tried the exit.

---

*This post is part of the [Gutenberg/Semantic series](https://rinie.github.io/2026/05/14/gutenberg-vs-semantic/). Related: [malloc() Is a Paragraph. The Page Is Someone Else's Problem.](https://rinie.github.io/2026/08/27/malloc-pages-versus-paragraphs/) on the interface that makes this possible, [Objects Need a Collector. Pages Don't.](https://rinie.github.io/2026/12/21/objects-need-a-collector-pages-dont/) on the object graph, and [Swappable Needs a Cheap Exit](https://rinie.github.io/2026/09/06/swappable-needs-a-cheap-exit/).*

Sources: Sergey Vilgelm on cross-platform Rust allocators, December 2026 (https://vilgelm.com/blog/19-cross-platform-rust-allocators-why-i-chose-mimalloc-over/). Value objects: https://openjdk.org/projects/valhalla/. The Java and .NET settings are general knowledge and were not re-checked for this post.
