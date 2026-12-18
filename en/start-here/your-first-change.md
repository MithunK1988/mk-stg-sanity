---
title: Your first change
internalDescription: Edit a page and get it to readers, from the portal and from a clone.
tags:
  - getting-started
  - git
  - writer
labels:
  - sample-content
seo:
  title: Make your first change in a Document360 Lotus project
  description: Edit this page, review the change, and publish it.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| The best way to understand this project is to change something in it. This page is a safe thing to change, because it is sample content and nobody is relying on it. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxyZWN0IHg9IjM2IiB5PSI0NCIgd2lkdGg9IjExMiIgaGVpZ2h0PSIxMzIiIHJ4PSIxMiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iNTIiIHk9IjY0IiB3aWR0aD0iNjAiIGhlaWdodD0iOSIgcng9IjQuNSIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjUyIiB5PSI4MiIgd2lkdGg9IjgwIiBoZWlnaHQ9IjkiIHJ4PSI0LjUiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSI1MiIgeT0iMTAwIiB3aWR0aD0iNzAiIGhlaWdodD0iOSIgcng9IjQuNSIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjUyIiB5PSIxMTgiIHdpZHRoPSI1MiIgaGVpZ2h0PSI5IiByeD0iNC41IiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iNTIiIHk9IjEzNiIgd2lkdGg9Ijc2IiBoZWlnaHQ9IjkiIHJ4PSI0LjUiIGZpbGw9IiNFMkU0RUUiLz48Y2lyY2xlIGN4PSI1MiIgY3k9IjE2MCIgcj0iNSIgZmlsbD0iIzM0RDM5OSIvPjxwYXRoIGQ9Ik0xNjAgOThoNDBNMjAwIDk4bC04LTV2MTB6TTIwMCAxMjRoLTQwTTE2MCAxMjRsOC01djEweiIgc3Ryb2tlPSIjQzlDQ0UwIiBzdHJva2Utd2lkdGg9IjIuNSIgZmlsbD0iI0M5Q0NFMCIvPjxyZWN0IHg9IjIxMiIgeT0iNjIiIHdpZHRoPSIxMTIiIGhlaWdodD0iOTYiIHJ4PSIyMiIgZmlsbD0iIzRGNDZFNSIvPjxwYXRoIGQ9Ik0yNDQgMTEycTI0LTMwIDQ4IDBxLTI0IDMyLTQ4IDB6IiBmaWxsPSIjZmZmIi8+PHBhdGggZD0iTTI2OCA5MnExNiAyMCAwIDQwcS0xNi0yMCAwLTQweiIgZmlsbD0iI0M3RDJGRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7inI/vuI88L3RleHQ+PC9zdmc+){width="320"} |
| --- | --- |

[d360]: # "/table"

## From the portal

[d360]: # 'multi-level-list styles="decimal,lower-alpha"'

1. Open this article in <span data-variable="editorName">{{variable.editorName}}</span>.
2. Change a sentence. Add your name to the end of this one, for instance.
3. Save, then Save to branch.
   1. Save keeps a draft in Document360. Save to branch commits the Markdown file to the branch.
   2. The branch you are working on is shown while you edit.
4. Take the change through review, then publish it.

[d360]: # "/multi-level-list"

**Saving to a branch writes a file; publishing is a separate act.** In an editor-first product those two are often the same moment. Here they are not: Save to branch commits your work to a branch, and readers see nothing until the change is published. That gap is the point of the product.

## From a clone, if you prefer

```bash
git clone <your repository>
cd docs/en/start-here
# edit your-first-change.md in whatever you use
git commit -am "Docs: first change"
git push
```

<span data-variable="platformName">{{variable.platformName}}</span> reads the change and the article updates. Nothing about editing in your own editor is second-class — the file you edited is the article.

**Both routes write the same file.** A page edited in the portal and a page edited in Vim produce the same Markdown. There is no "portal format" and no conversion step, which is what makes mixed teams workable.

## What a change looks like in Git

```diff
-The best way to understand this project is to read about it.
+The best way to understand this project is to change something in it.
```

A one-sentence edit is a one-line diff. This is the main practical reason the canonical Markdown matters: a reviewer sees the sentence that changed, not a reformatted file.

> [!CAUTION]
> **Avoid reflowing paragraphs you have not edited**
>
> Re-wrapping a paragraph to a different line length turns a one-word fix into a diff nobody can read. If your editor reformats on save, turn that off for Markdown.

## Things to try next

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r2c1=top;r2c2=top" border="none"'

| 1️⃣ Change a sentence and watch the diff. | 2️⃣ Add a callout, using the block menu rather than typing the syntax. |
| --- | --- |
| 3️⃣ Move this article above its siblings — note that this edits `d360.json`, not the file. | 4️⃣ Delete this article. It is sample content, and deleting it is a legitimate first change. |

[d360]: # "/table"

**If you can do those four, you can run this project.** Everything else in this documentation is detail on top of edit, review, publish.

[d360]: # 'snippet name="deleteMe"'
