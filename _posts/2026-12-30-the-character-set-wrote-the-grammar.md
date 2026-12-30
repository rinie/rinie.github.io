---
layout: post
title: "The Character Set Wrote the Grammar: Why ; Ends, _ Joins and { } Came Last"
date: 2026-12-30
tags: [gutenberg-semantic, ascii, syntax, semicolon, braces, shell, cmd, slint, history]
level: technical
description: "Each punctuation mark got its job from what it could be confused with. The period was already a decimal point, so ALGOL took the semicolon. The hyphen was already minus, so names got the underscore once ASCII-1967 turned a left arrow into one. Braces arrived last and stayed unsafe for years. Shell's fi and esac and CMD's parenthesized blocks are what you get when a closer can't be read on its own."
---

[The Last Item Is Not Special](https://rinie.github.io/2026/11/11/the-last-item-is-not-special/) ended on one test: can you tell from one line, without knowing its neighbors, where something starts and ends? The same test works one level down, on a single character. Most of the punctuation in today's languages got its job by passing it. The ones that failed it got moved, or kept their job and handed the reader the work of telling the meanings apart.

This is history told from the standard accounts. Where a choice has no documented rationale, the post says so.

---

## The Period Was Taken

The obvious way to end a statement is a period. Natural language does it, and several languages tried it. COBOL ends a sentence with `.`. Smalltalk separates statements with `.`. Prolog and Erlang end clauses with it, and Pascal ends the whole program with `end.`.

The trouble is that the period already had a job: the decimal point. COBOL uses `.` for both, and its best-known bug is a stray period that silently ends an `IF` scope early. The statement after it runs unconditionally, and nothing on that line looks wrong.

ALGOL 60 picked `;` instead. I know of no documented rationale. Avoiding the clash with `1.` and `3.14` is the likely reason, and `;` already meant "end of clause, more follows" in prose. ALGOL used it as a separator, so there's no `;` before `end`. C kept the character and made it a terminator. The [separator-versus-terminator argument](https://rinie.github.io/2026/11/11/the-last-item-is-not-special/) is about what happens to the last item. This one is about why the character was free to take the job at all.

---

## The Hyphen Was Minus

FORTRAN and ALGOL wrote formulas the way mathematics does: `a-b` is a subtraction. That rules out the hyphen inside names, because a reader can't tell `a-b` the name from `a-b` the difference without knowing which names exist.

Two languages kept the hyphen anyway, each by removing the ambiguity some other way:

- **COBOL** requires spaces around arithmetic operators. `GROSS-PAY` is one name; `GROSS - PAY` is a subtraction.
- **Lisp** writes arithmetic as prefix calls, `(- a b)`, so a minus never sits between two names. `make-hash-table` is safe.

The underscore came late. FORTRAN's character set had none, and names were short anyway. In ASCII-1963 the position `0x5F` held a left arrow, `←`, which Smalltalk used for assignment. ASCII-1967 turned that position into `_`, and Smalltalk's arrow shows up as `_` on later terminals for that reason. PL/I already allowed a "break character" in names, and C made `snake_case` the norm from 1972.

The hyphen returns wherever there's no arithmetic, or wherever spaces around operators are required again:

- **Filenames, branch names and URLs** have no arithmetic, so the hyphen costs nothing. This series' own slugs use it, and [Hiding the Waterline](https://rinie.github.io/2026/06/08/hiding-the-waterline/) covered what the hyphen signals in a branch name.
- **CSS** allows `font-size`, and in `calc()` the minus needs spaces: `calc(100% - 2rem)`. That's COBOL's rule.
- **Slint** goes one step further. Its language reference says underscores in identifiers are normalized to dashes, so `foo_bar` and `foo-bar` are the same name. It follows that a subtraction there needs its spaces.

The hyphen still has two traps outside arithmetic. A filename that starts with `-` is read as an option, which is why `rm -- -rf` exists. And a shell variable can't contain one: `$my-var` expands `$my` and appends `-var`. Environment variables stay `MY_VAR`.

---

## The Braces Came Last

The three bracket pairs arrived in order, and the order shows in the languages:

| Year | Blocks | Why |
|---|---|---|
| 1957 FORTRAN | none; arrays as `A(I)` | IBM's character set had no `[ ]` |
| 1960 ALGOL 60 | `begin ... end`; `[ ]` for subscripts | the reference language printed keywords in bold; machines spelled them `'BEGIN'` or `BEGIN` |
| 1963 ASCII | — | no lowercase, no `{ }` |
| 1964 PL/I | `DO; ... END;` | same reason, on EBCDIC |
| ~1967 BCPL | `$( ... $)` | braces defined, but few terminals could type them |
| 1967 ASCII | — | lowercase plus `{ \| } ~` |
| 1970 Pascal | `begin ... end`; `{ }` for comments, `(* *)` as fallback | Wirth assumed braces might be missing |
| ~1972 C | `{ }` | Bell Labs had full-ASCII Teletype Model 37 terminals |

Being in the standard didn't make braces safe. The national variants of ISO 646 reused the positions of `[ \ ] { | }` for local letters. On a German terminal `{` printed as `ä` and `}` as `ü`, so C code read `if (x) ä ... ü`. ANSI C (1989) added trigraphs for this, `??<` and `??>` for the braces. C95 added the more readable digraphs `<%` and `%>`. C23 removed the trigraphs, once ISO 8859 and then Unicode had made the national variants history.

That's why there are two generations of block syntax. Keyword blocks come from the time braces couldn't be relied on: ALGOL, Pascal, PL/I, Ada, and PL/SQL's `BEGIN ... END;`. Brace blocks start with C and continue through Java, JavaScript, Rust, Swift, Kotlin and Slint. Parentheses came first because every character set had them, and mathematics already used them. Braces came last because they weren't on the keyboard.

---

## fi, esac, and the Missing od

[The YAML/JSON post](https://rinie.github.io/2026/05/21/yaml-json-config-formats/) argued why `fi` and `esac` read worse than `}`: you have to remember which block you're in to recognize the closer. Their origin is worth adding, with one correction to that post. They aren't Bash's; Bash inherited them in 1989. They come from the Bourne shell in Version 7 Unix (1979), and before that from ALGOL 68, where `if ... fi`, `case ... esac` and `do ... od` were the rule. Steve Bourne liked ALGOL 68 enough to write the shell's own C source with macros that made it look like ALGOL 68, a dialect known as Bournegol.

The shell couldn't keep the scheme consistent. A loop closes with `done`, not `od`, because `od` was already the octal dump command. So the closers are `fi`, `esac`, `done`, `;;` and, for grouping, `}` with a mandatory space after `{` and a `;` before `}`. Five closers for one concept. `case` patterns end with an unmatched `)`, which breaks parenthesis matching unless you write the optional `(`. And `[` is a command, `test`, whose last argument happens to be `]`.

Named closers aren't the problem by themselves. Ada writes `end if;` and `end loop;`: the closer says what it closes and ends with a terminator. You can stop on any `end` and know both that a block ended and which kind. Shell kept the "closer names its opener" idea and dropped the consistency that makes it readable.

CMD has the opposite problem. Its blocks use parentheses, but CMD reads and expands a whole parenthesized block before running any of it:

```cmd
for %%f in (*.md) do (
  set name=%%f
  echo %name%
)
```

This prints the value `name` had before the loop, every time. The fix is `setlocal enabledelayedexpansion` and `!name!`. The same parse-the-whole-block rule is why `) else (` must sit on one line, and why a `)` inside an `echo` closes the block early unless escaped as `^)`. A line inside the block can't be understood on its own, because its meaning depends on when the whole block was parsed. That's depth-first reading imposed by the interpreter.

---

## Read Locally

| Character | Was already | Where the job went |
|---|---|---|
| `.` | decimal point | statements ended with `;` |
| `-` | minus | names joined with `_`, until spaces around operators were required again |
| `{ }` | missing, then national letters | blocks used keywords until terminals caught up |
| `fi`, `esac` | — | a closer you can only read by knowing its opener |
| CMD `( )` | — | a block you can only read by knowing when it was parsed |

Every move in that table goes the same way: toward a character whose meaning can be read from the character itself, without looking at its neighbors or remembering where you are. Where a language kept an ambiguous character, it added a rule to take the ambiguity away again, such as COBOL's spaces, Lisp's prefix notation, or Slint's normalized names. The character set set the constraints. The grammar is what each language did about them.

---

*This post is part of the [Gutenberg/Semantic series](https://rinie.github.io/2026/05/14/gutenberg-vs-semantic/). Related: [The Last Item Is Not Special](https://rinie.github.io/2026/11/11/the-last-item-is-not-special/) on terminators and the one-line test, [YAML, JSON, and the Config File That Fights Back](https://rinie.github.io/2026/05/21/yaml-json-config-formats/) on braces against closing keywords, and [The Brick That Sticks Out](https://rinie.github.io/2026/06/09/brick-that-sticks-out/) on the closing brace as a landmark.*

Sources: [Slint language reference, identifiers](https://releases.slint.dev/1.0.0/docs/slint/src/reference/identifiers) (underscores normalized to dashes). The rest is the standard history of ALGOL 60, ASCII-1963 and -1967, ISO 646, the C standards and the Bourne shell, from memory and not re-checked for this post.
