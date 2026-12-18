---
title: What a Document360 Lotus project is
internalDescription: The product-type distinction, what Git being the source of truth means in practice.
tags:
  - getting-started
  - git
  - writer
labels:
  - sample-content
seo:
  title: What a Document360 Lotus project is
  description: Git as the source of truth, and what that changes for a writer.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| <span data-variable="platformName">{{variable.platformName}}</span> has two product types. This project is the Git-backed one. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxyZWN0IHg9IjM2IiB5PSI0NCIgd2lkdGg9IjExMiIgaGVpZ2h0PSIxMzIiIHJ4PSIxMiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iNTIiIHk9IjY0IiB3aWR0aD0iNjAiIGhlaWdodD0iOSIgcng9IjQuNSIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjUyIiB5PSI4MiIgd2lkdGg9IjgwIiBoZWlnaHQ9IjkiIHJ4PSI0LjUiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSI1MiIgeT0iMTAwIiB3aWR0aD0iNzAiIGhlaWdodD0iOSIgcng9IjQuNSIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjUyIiB5PSIxMTgiIHdpZHRoPSI1MiIgaGVpZ2h0PSI5IiByeD0iNC41IiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iNTIiIHk9IjEzNiIgd2lkdGg9Ijc2IiBoZWlnaHQ9IjkiIHJ4PSI0LjUiIGZpbGw9IiNFMkU0RUUiLz48Y2lyY2xlIGN4PSI1MiIgY3k9IjE2MCIgcj0iNSIgZmlsbD0iIzRGNDZFNSIvPjxwYXRoIGQ9Ik0xNjAgOThoNDBNMjAwIDk4bC04LTV2MTB6TTIwMCAxMjRoLTQwTTE2MCAxMjRsOC01djEweiIgc3Ryb2tlPSIjQzlDQ0UwIiBzdHJva2Utd2lkdGg9IjIuNSIgZmlsbD0iI0M5Q0NFMCIvPjxyZWN0IHg9IjIxMiIgeT0iNjIiIHdpZHRoPSIxMTIiIGhlaWdodD0iOTYiIHJ4PSIyMiIgZmlsbD0iIzRGNDZFNSIvPjxwYXRoIGQ9Ik0yNDQgMTEycTI0LTMwIDQ4IDBxLTI0IDMyLTQ4IDB6IiBmaWxsPSIjZmZmIi8+PHBhdGggZD0iTTI2OCA5MnExNiAyMCAwIDQwcS0xNi0yMCAwLTQweiIgZmlsbD0iI0M3RDJGRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn4yxPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

| | <span data-variable="productType">{{variable.productType}}</span> | <span data-variable="siblingType">{{variable.siblingType}}</span> |
| :--- | :--- | :--- |
| Source of truth | A Git repository | Document360 |
| An article is | A Markdown file | A record in Document360 |
| Order of pages | A manifest file in the repository | Arranged in the portal |
| Reuse objects | Files under `.document360/` | Records in the portal |
| Editing | <span data-variable="editorName">{{variable.editorName}}</span>, or any editor you like | <span data-variable="editorName">{{variable.editorName}}</span> |

Both are supported, and neither is a migration path to the other.

## What "source of truth" actually means

Three consequences, and they are the whole of it:

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r1c3=top" border="none"'

| 1️⃣ **The files are the content.**<br>Not a copy of it, not an export of it. If you clone the repository you have the documentation. | 2️⃣ **The history is Git's history.**<br>Who changed what, and when, is a commit log — the same log your engineers already know how to read. | 3️⃣ **Anything that can edit a text file can edit your documentation.**<br>The portal, your own editor, a script, or a colleague's pull request. |
| --- | --- | --- |

[d360]: # "/table"

**Markdown is the stored form, not an export.** The file on disk is what <span data-variable="platformName">{{variable.platformName}}</span> reads and writes. There is no separate database copy that the Markdown is generated from, which is what makes the repository trustworthy as a source of truth.

## Who this suits

[d360]: # "tabs"

<details>
<summary>This product type suits you if</summary>

- Your docs sit beside code that changes with them
- Engineers contribute, or should
- You want review to look like code review
- You already have CI you want docs to run through

</details>

<details>
<summary>The other one may suit you better if</summary>

- Your writers never want to see a repository
- Content is written entirely by a docs team
- You want approval to look like a workflow state
- You have no Git practice to build on

</details>

[d360]: # "/tabs"

## What it does not change

**You still get a knowledge base site, search, categories, tags and feedback.** Being Git-backed changes where content is stored. It does not reduce what readers get — the reader-facing product is the same one. See [Your readers](../your-readers/README.md).

## The honest trade-off

A repository introduces concepts a writer did not previously need: branches, merges, and the occasional conflict. <span data-variable="platformName">{{variable.platformName}}</span> hides most of that for people who want it hidden, and the rest of this section is about the parts that do reach you.

> [!CAUTION]
> **A Git-backed project has one genuinely new failure mode**
>
> Two people editing the same page in different places, which in an editor-first product cannot happen. [When two people edit](../review-and-publishing/when-two-people-edit.md) is the page about that, and it is worth reading before it happens rather than afterwards.

[d360]: # 'snippet name="deleteMe"'
