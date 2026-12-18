---
type: page
title: Writing
icon: ✍️
tags:
  - editor
  - writer
labels:
  - sample-content
seo:
  title: Writing in a Document360 Lotus project
  description: The editor, the blocks available to you, and how to reuse content.
display:
  toc: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| The editor, the blocks available to you, and how to reuse content. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxyZWN0IHg9Ijg4IiB5PSIyMiIgd2lkdGg9IjE1MCIgaGVpZ2h0PSIxNzYiIHJ4PSIxMiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iMTA2IiB5PSI0MiIgd2lkdGg9IjkwIiBoZWlnaHQ9IjEyIiByeD0iNiIgZmlsbD0iIzFGMjIzNSIvPjxyZWN0IHg9IjEwNiIgeT0iNjgiIHdpZHRoPSIxMTQiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIxMDYiIHk9IjgyIiB3aWR0aD0iMTA0IiBoZWlnaHQ9IjYiIHJ4PSIzIiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iMTA2IiB5PSI5NiIgd2lkdGg9IjExMCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjEwNiIgeT0iMTEwIiB3aWR0aD0iNzAiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIxMDYiIHk9IjEzMCIgd2lkdGg9IjExNCIgaGVpZ2h0PSIzNiIgcng9IjgiIGZpbGw9IiNDN0QyRkUiLz48cmVjdCB4PSIxMTYiIHk9IjE0MiIgd2lkdGg9IjgwIiBoZWlnaHQ9IjUiIHJ4PSIyLjUiIGZpbGw9IiNmZmYiLz48cmVjdCB4PSIxMTYiIHk9IjE1MiIgd2lkdGg9IjYwIiBoZWlnaHQ9IjUiIHJ4PSIyLjUiIGZpbGw9IiNmZmYiLz48ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyMzIgMTIwKSByb3RhdGUoMzUpIj48cmVjdCB4PSIwIiB5PSItOCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjE2IiByeD0iNCIgZmlsbD0iIzRGNDZFNSIvPjxwYXRoIGQ9Ik04MC04bDE4IDgtMTggOHoiIGZpbGw9IiMxRjIyMzUiLz48cmVjdCB4PSItMTAiIHk9Ii04IiB3aWR0aD0iMTQiIGhlaWdodD0iMTYiIHJ4PSI0IiBmaWxsPSIjQzlDQ0UwIi8+PC9nPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7inI3vuI88L3RleHQ+PC9zdmc+){width="320"} |
| --- | --- |

[d360]: # "/table"

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r1c3=top" border="none"'

| 🖊️ **[The editor](the-editor.md)**<br><span data-variable="editorName">{{variable.editorName}}</span>, and what it writes to disk | 🧱 **[Blocks](blocks.md)**<br>Every block you can add, and what each becomes in Markdown | ♻️ **[Reuse](reuse.md)**<br>Snippets, variables and glossary terms |
| --- | --- | --- |

[d360]: # "/table"

## One thing worth knowing before you start

Your article is a Markdown file, and the blocks you insert are written into that file in a specific form. You do not have to think about it — but when you look at a diff, or edit a file outside the portal, it helps to know that the form is deliberate and that keeping it is what stops the editor rewriting your file later.

> [!NOTE]
> **Write in the editor, read the Markdown when you are curious**
>
> Nobody needs to learn the syntax to use this product. The reason these pages show it at all is that in a Git-backed project you will eventually see a diff, and an unexplained diff is unsettling.

## The shape of an article

Every article is front matter, then content:

```markdown
---
title: The article's title
tags:
  - writer
---

Content starts here.
```

Front matter carries the metadata — title, tags, SEO, display options. See Front matter for the full set of keys.

[d360]: # 'snippet name="deleteMe"'
