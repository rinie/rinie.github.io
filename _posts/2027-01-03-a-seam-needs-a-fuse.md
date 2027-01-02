---
layout: post
title: "A Seam Needs a Fuse: One Router Grounded a Country"
date: 2027-01-03
tags: [gutenberg-semantic, air-traffic-control, faa, network, multicast, meterkast, dumb-wires, layers, migration]
level: general
description: "On November 13 a router swap at a radio site in Arkansas ended in a nationwide ground stop. The device sat on the seam between the old circuit network and the new packet network, with a multicast feature switched on that nobody needed there. Splitting layers lets you replace them one by one. It only stays safe if a fault can't cross the seam."
---

Yesterday's post, [Don't Port the Knot](https://rinie.github.io/2027/01/02/dont-port-the-knot/), argued for splitting an old system into layers, so that each can be proven and replaced on its own. It gave air traffic control as the hard case. But the FAA had already supplied the other half of the argument in November: what happens when the layers are split but the seam between them has no fuse.

---

## One Site, Seventeen Facilities

On November 13 a contractor was replacing a 25-year-old Cisco router with a new Juniper one at a radio site in El Dorado, Arkansas. A first attempt in October had been called off. This time the primary fiber line had a fault, the router wouldn't configure, and the technician pushed it through. The trouble moved to the backup copper line, a flood of messages spread over the network, and radar and communications became unstable at 17 key facilities. All departures in the country were stopped.

That is the FAA's preliminary account. L3Harris, the contractor that runs the network, calls it an incompatibility between two types of router. On December 2 the Transportation Secretary said the FAA still hadn't received the logs.

---

## The New Box Could Do More Than the Old Wire

The device wasn't an ordinary router. Antonio Neri, CEO of Hewlett Packard Enterprise, which owns Juniper, described it as a circuit-to-packet platform: a bridge between the old time-division network and the modern IP one. It was the seam, in a box.

He also said it "operated as configured". The problem was a multicast feature that was switched on and not needed there.

An old circuit is a [dumb wire](https://rinie.github.io/2026/09/05/in-praise-of-dumb-wires/). It has two ends, and what goes in at one comes out at the other. It can fail, but it can't tell everybody about it. Multicast can, because sending one message to many receivers is what it is for. The new box brought a talent to the seam that the old wire never had, and nobody had asked for it.

So the first rule for a seam: the replacement does what the old part did, and everything else starts switched off. In yesterday's post that was step two, port it ugly. It holds for a router as much as for a payroll run.

---

## The Meterkast Has Fuses

[The Meterkast Pattern](https://rinie.github.io/2026/08/03/the-meterkast-pattern/) was about the cabinet where the public grid becomes your private wiring. That post talked about the meter and skipped the fuses next to it. When the washing machine shorts, one group goes dark. The rest of the house stays on, and the street never hears of it.

In Arkansas there was a backup line but no fuse. A backup answers the question "what if this line fails?" A fuse answers a different one: "what if this line goes mad?" Without the second, the backup is just another way out for the fault.

For a network the fuse is dull equipment: a limit on how much one site may send, and a rule that cuts the site off when it goes over. Losing one radio site is a bad day for Arkansas. It should not be able to become a bad day for Boston.

---

## Rate the Seam, Not the Building

The FAA had rated the site non-critical and low risk, so its own technicians weren't watching. As a building, that was a fair rating. But the risk of a change isn't in how important the place is. It is in how far a fault can travel from there, and this box was connected to everything.

With a fuse, the rating would have been right. Small sites are low risk once you have made sure they can only hurt themselves.

---

## The Floppy Disks Show the Other Way

The same FAA is also retiring its floppy disks. Four old information displays, one of them running on MS-DOS, make way for a single new system at 435 facilities. The screens show weather, notices and airport status. They are a layer of their own, and the rollout starts with three airports and two data processing hubs. If Nashville has a bad week, Nashville has a bad week.

One thing to watch: four systems become one. Four awkward displays don't fail on the same morning. One good one can, in 435 places. Merging layers saves work, and it also removes a fuse.

The same goes double for what comes later. A second phase is meant to replace both the en route and the terminal tracking systems with one common platform, which according to the GAO doesn't exist on the market yet.

---

## Build a New System, or Build the Fuses First

FAA Administrator Bryan Bedford told Congress that the answer is not to keep patching the old system but to build a new one. But the old system wasn't what failed here. The step from old to new was, and a bigger program has more of those steps.

For each one, four questions are enough:

1. Does the new part do only what the old part did?
2. If it goes mad, where does that stop?
3. Has somebody tried it with the bad line, and not only with the good one?
4. Can the technician go back, and is he allowed to?

Separate layers let you change one thing at a time. Fuses let you be wrong about it.

---

*This post is part of the [Gutenberg/Semantic series](https://rinie.github.io/2026/05/14/gutenberg-vs-semantic/). Related: [Don't Port the Knot](https://rinie.github.io/2027/01/02/dont-port-the-knot/) on splitting the layers, [The Meterkast Pattern](https://rinie.github.io/2026/08/03/the-meterkast-pattern/) on the cabinet at the boundary, and [In Praise of Dumb Wires](https://rinie.github.io/2026/09/05/in-praise-of-dumb-wires/) on parts that add nothing.*

Sources: Jeremy Hsu, [FAA's root-cause analysis of nationwide ground stop may neglect bigger problem](https://arstechnica.com/gadgets/2026/12/us-plan-to-fix-root-cause-of-air-traffic-ground-stop-misses-need-for-oversight/), Ars Technica, December 1, 2026, including Neri's remarks to CRN; Jon Brodkin, [FAA to finally ditch floppy disks](https://arstechnica.com/tech-policy/2026/11/faa-to-finally-ditch-floppy-disks-in-what-it-calls-historic-tech-upgrade/), Ars Technica, November 6, 2026; [FedScoop](https://fedscoop.com/faa-groundstop-cause-root-analysis-preliminary-hearing/) on the sequence of events; [CTV News](https://www.ctvnews.ca/world/article/faa-leader-says-ground-stop-caused-by-bad-installation-of-new-router-and-flaw-in-a-fiber-optic-line/) on the 17 facilities; [GAO-26-107992](https://files.gao.gov/reports/GAO-26-107992/index.html) on the second phase. The analysis is preliminary, and how the flood spread has not been published in detail. That the network lacked a working limit per site is my reading of the outcome.
