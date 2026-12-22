---
layout: post
title: "Folders Are Files. Labels Shouldn't Be."
date: 2026-12-22
tags: [gutenberg-semantic, email, mbox, jmap, thunderbird, gmail, labels, backup]
level: technical
description: "Thunderbird makes a folder and a file the same thing, so moving a message rewrites storage. Splitting them gives mbox files partitioned by time, labels as an append-only log, a JMAP client on top, and a backup that only copies what is still changing."
---

Gmail stops fetching mail from other accounts in January 2027. Gmailify, POP fetching and "Send as" for outside addresses go at the same time. For years Gmail was where my other mail ended up, so I needed somewhere else for it to live: 26 years of Thunderbird, Gmail and two POP3 accounts, about 45,000 messages and 7.6 GB.

## From One Folder, One Mbox to One Folder, Twenty Mboxes

In Thunderbird a folder is a file. Filing a message under a project moves bytes from one mbox to another. Deleting leaves a hole until the folder is compacted. The Inbox is one file that keeps growing, and mine reached 631 MB, all of which a backup copies again after one new mail.

The folder and the file don't have to be the same thing. Where the bytes live is a storage question. What a message is about is a question of meaning, and it has more than one answer. Gmail got that half right years ago with labels.

Maildir goes the other way and gives every message its own file. Moving is cheap, and the price is a shitload of small files, each wasting part of a disk block and each one something for the backup to visit.

So one folder is no longer one mbox. An Inbox that reaches back to 2000 is spread over twenty-odd year files plus `recent.mbox`, and each of those files holds mail from many folders.

- **Bytes** go into mbox files partitioned by time, every message stored once, byte for byte.
- **Labels** are an append-only log beside them. Thunderbird folders, Gmail labels and accounts all become labels. Filing a message adds a line and moves no mail.
- **The index** is a DuckDB database that can be thrown away and rebuilt from the other two.

## The Split Is a Date

Mail has two lives. While it is hot it can still be thrown away; later it is history. The line between them comes from Gmail, which empties its Trash after 30 days. A 60-day window leaves room for that: a message trashed in its first month is gone for good before it is old enough to reach the archive.

So new mail lands in `recent.mbox`, where a delete really deletes: the message is cut out of the file and never makes it into the archive proper. Once a month, mail older than 60 days moves on to the file for the current year. Year files are only appended to. Deleting something there adds a status to the label log and leaves the bytes alone. A closed year never changes again.

The backup follows from this. A run copies about 220 MB of the 7.6 GB: mostly `recent.mbox`, plus the label log and a few small state files. The year files are copied only after the monthly move.

mbox gets blamed for what the ever-growing Inbox does. A file that is closed is about as dumb a wire as mail has: any mail tool can read it, a backup skips it, and one message is one seek if an index holds its offset and length.

## Why a Different Client

The split only helps if the screen shows labels and not files. IMAP is built around mailboxes, and Thunderbird and Maildir clients around folders, and none of those UIs worked well for this. So a small local JMAP server reads the archive and Bulwark shows it in the browser. In JMAP a message can sit in several mailboxes at once, which is the label model in the protocol.

Gmail stays my main client. It is no longer the only place the mail exists.

---

*This post is part of the [Gutenberg/Semantic series](https://rinie.github.io/2026/05/14/gutenberg-vs-semantic/). Related: [Your Email Address Is Hostage](https://rinie.github.io/2026/05/25/email-address-hostage/) on mail you can take with you, [Below the Waterline, Identity Is a Label Too](https://rinie.github.io/2026/08/21/waterline-identity-is-a-label-too/) on labels over keys, and [The Best Dumb Wire](https://rinie.github.io/2026/09/07/the-best-dumb-wire/) on paged bytestreams.*

Sources: the code and design notes are at https://github.com/rinie/mail-archive. Gmail's end date is from TechRepublic, November 30, 2026 (https://www.techrepublic.com/article/news-gmail-january-2027-gmailify-pop-send-as/).
