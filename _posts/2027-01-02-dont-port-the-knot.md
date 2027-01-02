---
layout: post
title: "Don't Port the Knot: COBOL to One Big Java Is Still One Big Program"
date: 2027-01-02
tags: [gutenberg-semantic, cobol, mainframe, migration, sql, agents, layers, testing, moores-law]
level: technical
description: "A phone now outruns a 2004 database workstation, so old batch jobs are rarely a speed problem. Agents make the rewrite cheap, which leaves the proof as the expensive part: one published COBOL to Java project spent 70 to 80 percent of its time on testing. Separate queries, rules, screens and plumbing, and each layer can be proven and replaced on its own."
---

In December 2024 the DuckDB team ran TPC-H at scale factor 100 on two phones. A Samsung Galaxy S24 Ultra finished in 235 seconds. The research system they compared it with, on an Itanium2 workstation in 2004, took 408. An iPhone 16 Pro missed that mark, even packed in dry ice.

That isn't a mainframe benchmark. It is scans and joins, not thousands of small updates that must never get lost. But it does suggest that a nightly batch job sized for the hardware of decades ago is rarely waiting for a faster machine.

So what is so hard about moving it?

---

## The Rewrite Got Cheap, the Proof Didn't

In 2018 a team described moving a US newspaper's home delivery system, more than two million lines of COBOL in use since 1979, to Java and Oracle. An attempt to redevelop it between 2006 and 2009 had failed. This time a tool translated the code, at an estimated cost of less than a tenth of that earlier attempt. It still went live a year late, and testing took 70 to 80 percent of the project's time.

That was before coding agents. Agents push the cost of writing the new code down further, and do little by themselves for the other 70 to 80 percent. [Finding Got Cheap. Fixing Didn't.](https://rinie.github.io/2026/12/12/finding-got-cheap-fixing-didnt/) was the same story for security bugs.

They can't be trusted to read the old code alone either. Swimm, which sells a tool for this job, ran Claude Code three times over two Medicare payment programs. On the one of 4,692 lines it mentioned 69 to 86 percent of the paragraphs. On the one of 18,835 lines it mentioned 24 to 35 percent, and the number of rules it found ranged from 140 to 226. That is two programs, tested by a competitor. Still, it points the way you'd expect: the bigger the knot, the less of it gets read.

---

## The Same Knot in Java

The newspaper's translation worked. The papers were delivered. But the authors say new features remained hard, because the Java still needed someone who knew the COBOL idioms, and Java developers weren't keen on working in it.

That is what you get from porting everything into one language. The queries, the rules, the screens and the restart logic were tangled in COBOL, and now they are tangled in Java. Moving the lot into a document database does the same with a different vendor.

It can be slower too. MongoDB describes insurance batch jobs that ran 25 to 30 times slower after a like-for-like move from PL/SQL to Java and MongoDB. Among the causes it lists are network round trips and per-record operations where there used to be set-based ones. Its framework brought them back to par and sometimes well past it, by its own account. The query layer had been dissolved into application code, and somebody had to build it again.

---

## The Plumber and the Electrician

In a house the plumber and the electrician each have their own pipes, their own standard and their own inspection. You can replace the wiring without opening the water main. [Taste Comes Last](https://rinie.github.io/2026/08/07/taste-comes-last/) was about why that lets them work without waiting for each other. For a migration the inspection matters more: each layer can be tested alone.

| Layer | Lives in | How you prove it |
|---|---|---|
| Queries | `.sql` files | Same rows as the old read |
| Business rules | Plain functions, no database, no screen | Same answer for the same input |
| UI | Screens and forms | The user can do the same job |
| Plumbing | Scheduling, restart, files, messages | Kill it halfway, and it resumes correctly |

COBOL already knew part of this. The Data Division describes the records apart from the Procedure Division that works on them. A program reads a logical file name, and the job control outside it says which dataset that is today. CICS screens have their own map definitions. What never got a place of its own was the business rule, so it ended up in the paragraph that happened to be reading the record.

---

## Finding the Seams, Forty Years Later

[Knowing Your Craft](https://rinie.github.io/2026/07/14/knowing-your-craft/) had an architect set the seams first and then step back. Here nobody can. The system has been running since 1979, and the seams have to be found along the waterline afterwards.

Being late has one advantage: you can see what moved. In 1979 the split between rule, query and screen was a guess. Decades later the change history shows it. The hardware was replaced many times, the screens now and then, the rates every year, and some rules never. Parts that kept changing at different speeds belong in different layers, and where two speeds meet inside one paragraph, there is your seam.

---

## One Rule, One Place

Take the line amount on a delivery bill. The query only fetches and sorts:

```sql
SELECT d.CustomerId
     , d.DeliveryDate
     , d.Copies
     , r.PriceMills
  FROM Delivery d
     , Rate r
 WHERE r.RateCode = d.RateCode
   AND d.Billed = 'N'
 ORDER BY d.CustomerId
        , d.DeliveryDate
```

The rule only decides:

```js
// COBOL COMPUTE without ROUNDED cuts off the remainder
export const lineAmountCents = ({ copies, priceMills }) =>
  Math.trunc((copies * priceMills) / 10);
```

That comment is the whole migration problem in one line. In COBOL the rule is a word that isn't there. Leave out `ROUNDED` and the fraction is dropped. A translator, human or agent, who writes `Math.round` produces clean code that is a cent off on some of the bills. As a separate function it takes one test to catch. Inside a 19,000-line program it takes a customer.

The split has a price. Fetching a row, deciding, and writing it back one at a time is the slow pattern all over again, so the rule has to work on a batch of rows, with reads and writes in bulk. Sometimes a rule has to move into the SQL to be fast enough. Then it gets its own named view and its own test, so that it is still one rule in one place.

---

## First the Same, Then Apart

The order matters, because changing the structure and the behavior in one step leaves you with a difference you can't explain.

1. **Record the old system.** Keep real input and real output, including month-end and year-end. That is the answer key.
2. **Port it ugly.** Same structure, same order, same rounding. Compare the output until every difference is explained.
3. **Pull out one layer at a time.** Queries first, since that is where the record-by-record time goes. Run the same comparison after each step.
4. **Then improve.** Replace a layer when there is a reason to, and leave the others alone.

This is where cheap hardware and agents do pay off. Replaying a year of nightly runs is a batch job, and batch jobs got cheap. An agent can write the comparison, sort the differences and propose a cause for each. Somebody who knows the business still has to say whether a difference is a bug or a rule nobody wrote down.

And it's where the split earns its keep afterwards. With four layers you can change database without touching the rules, or change the screens without touching the queries. With one big Java program, the next migration starts where this one did.

---

## Where There Is No Answer Key

Batch is the friendly case: last night's output tells you whether you got it right. Air traffic control is not. It runs live against deadlines, nobody can plan to stop it for a cutover, and much of the work is hardware. The FAA's plan lists 27,625 radios and 612 radars. You can replay recorded traffic through new software, but the recordings mostly hold ordinary days, and the system is there for the other ones. Splitting the layers still helps there, as long as a fault can't cross from one to the next: [A Seam Needs a Fuse](https://rinie.github.io/2027/01/03/a-seam-needs-a-fuse/) is about the router swap that did stop it, unplanned, in November.

So the question to ask of an old system isn't how old it is or how many lines it has. Ask how you would know that the new one is right. If the answer is a file you can compare, start. If it isn't, build that first.

---

*This post is part of the [Gutenberg/Semantic series](https://rinie.github.io/2026/05/14/gutenberg-vs-semantic/). Related: [Finding Got Cheap. Fixing Didn't.](https://rinie.github.io/2026/12/12/finding-got-cheap-fixing-didnt/) on what agents leave expensive, [Taste Comes Last](https://rinie.github.io/2026/08/07/taste-comes-last/) on trades that don't wait for each other, and [Don't Go Down With Your Iceberg](https://rinie.github.io/2026/06/13/dont-go-down-with-your-iceberg/) on keeping the SQL separate.*

Sources: [Running TPC-H SF100 on Mobile Phones](https://duckdb.org/2024/12/06/duckdb-tpch-sf100-on-mobile), DuckDB; [COBOL to Java and Newspapers Still Get Delivered](https://arxiv.org/pdf/1808.03724), arXiv, 2018; [Can Claude Code Really Understand COBOL Applications?](https://techchannel.com/artificial-intelligence/claude-code-and-cobol/), Omer Rosenbaum of Swimm, TechChannel; [Modernizing Core Insurance Systems](https://mongodb.com/company/blog/technical/modernizing-core-insurance-systems-breaking-batch-bottleneck), MongoDB; [BNATCS Fact Sheet](https://www.faa.gov/newsroom/brand-new-air-traffic-control-system-bnatcs-fact-sheet), FAA. The Swimm and MongoDB figures are vendor figures. The billing example is made up.
