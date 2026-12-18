---
title: Reuse
internalDescription: "Snippets, variables and glossary terms, including the glossary's repository gap."
tags:
  - editor
  - writer
labels:
  - sample-content
seo:
  title: Snippets, variables and glossary terms in Document360
  description: Write something once and use it everywhere, and know where each kind is stored.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| Three mechanisms, for three different sizes of thing. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxyZWN0IHg9Ijg4IiB5PSIyMiIgd2lkdGg9IjE1MCIgaGVpZ2h0PSIxNzYiIHJ4PSIxMiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iMTA2IiB5PSI0MiIgd2lkdGg9IjkwIiBoZWlnaHQ9IjEyIiByeD0iNiIgZmlsbD0iIzFGMjIzNSIvPjxyZWN0IHg9IjEwNiIgeT0iNjgiIHdpZHRoPSIxMTQiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIxMDYiIHk9IjgyIiB3aWR0aD0iMTA0IiBoZWlnaHQ9IjYiIHJ4PSIzIiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iMTA2IiB5PSI5NiIgd2lkdGg9IjExMCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjEwNiIgeT0iMTEwIiB3aWR0aD0iNzAiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIxMDYiIHk9IjEzMCIgd2lkdGg9IjExNCIgaGVpZ2h0PSIzNiIgcng9IjgiIGZpbGw9IiNDN0QyRkUiLz48cmVjdCB4PSIxMTYiIHk9IjE0MiIgd2lkdGg9IjgwIiBoZWlnaHQ9IjUiIHJ4PSIyLjUiIGZpbGw9IiNmZmYiLz48cmVjdCB4PSIxMTYiIHk9IjE1MiIgd2lkdGg9IjYwIiBoZWlnaHQ9IjUiIHJ4PSIyLjUiIGZpbGw9IiNmZmYiLz48ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyMzIgMTIwKSByb3RhdGUoMzUpIj48cmVjdCB4PSIwIiB5PSItOCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjE2IiByeD0iNCIgZmlsbD0iIzRGNDZFNSIvPjxwYXRoIGQ9Ik04MC04bDE4IDgtMTggOHoiIGZpbGw9IiMxRjIyMzUiLz48cmVjdCB4PSItMTAiIHk9Ii04IiB3aWR0aD0iMTQiIGhlaWdodD0iMTYiIHJ4PSI0IiBmaWxsPSIjQzlDQ0UwIi8+PC9nPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7imbvvuI88L3RleHQ+PC9zdmc+){width="320"} |
| --- | --- |

[d360]: # "/table"

[d360]: # 'table fit-width="true" border="inner"'

| | Reuses | Stored in this project as |
| :--- | :--- | :--- |
| **Snippet** | A block, or several | `.document360/snippets/global/<name>.md` |
| **Variable** | A word or a value, inline | An entry in `.document360/variables.json` |
| **Glossary term** | A term, inline, with a definition on hover | One Markdown file per term |

[d360]: # "/table"

## Snippets

A snippet is a Markdown file holding content you use in several articles. Change the file and every article that includes it changes.

```markdown
---
name: supportFooter
description: Where to get help, at the end of an article.
contentType: markdown
---

Content goes here, and it can contain any block.
```

Insert one from the editor, and the article gets a single line referring to it by name.

**A snippet is a block, not a phrase.** It is inserted between paragraphs, not inside one. For something that belongs inside a sentence — a product name, a version number — use a variable.

## Variables

A variable is a named value, substituted wherever it appears. These articles use five:

| Variable | Value |
| :--- | :--- |
| `productType` | <span data-variable="productType">{{variable.productType}}</span> |
| `siblingType` | <span data-variable="siblingType">{{variable.siblingType}}</span> |
| `editorName` | <span data-variable="editorName">{{variable.editorName}}</span> |
| `docsRoot` | <span data-variable="docsRoot">{{variable.docsRoot}}</span> |
| `platformName` | <span data-variable="platformName">{{variable.platformName}}</span> |

Every one of those table cells is the variable, not a copy of its value — change `.document360/variables.json` and this table changes with it.

**Variables are for things that change, not for every repeated word.** A product name that marketing might rename, a URL that will move, a version you will bump. Turning ordinary nouns into variables makes the Markdown harder to read for no benefit.

## Glossary terms

A glossary term marks a word in your text and shows its definition to the reader.

Terms are files like everything else: **one Markdown file per term** in the workspace's glossary folder, named for the term's slug. Front matter holds the term and its aliases, the body holds the definition, and an image in the definition is plain Markdown in that body.

**Glossary terms sync both ways, like snippets.** A term you add in Document360 is a pending change that reaches Git through Publish. A term added, changed or deleted in Git is imported with the sync, under the same all-or-nothing rules as any other content — and it can raise a conflict like any other file.

Terms belong to one workspace: they are highlighted only in that workspace's articles, and an article can use only its own workspace's terms.

> [!CAUTION]
> **A term is only useful where the reader meets the word**
>
> Marking the same term on forty pages produces forty dotted underlines nobody hovers over. Mark it where somebody is genuinely likely to be new to the word, which is usually its first appearance in a category rather than its first appearance on a page.

## Choosing between them

[d360]: # 'mermaid caption="Work down this and you will pick the right one."'

```mermaid
flowchart TD
  A[Something repeated] --> B{Inside a sentence?}
  B -- yes --> C{Needs a definition shown?}
  C -- yes --> D[Glossary term]
  C -- no --> E[Variable]
  B -- no --> F{More than a paragraph?}
  F -- yes --> G[Snippet]
  F -- no --> H[Just write it twice]
```

[d360]: # "/mermaid"

**"Just write it twice" is a real answer.** Two copies of one sentence cost nothing to maintain. Reuse earns its complexity at three or four uses, not at two, and a project with forty snippets is harder to edit than one with eight.

## Reuse and review

Because snippets and variables are files, a change to one is a change in a branch, reviewed like any other. That is the advantage and also the thing to watch:

**Editing a snippet changes every article that uses it.** The diff shows one file. The effect is on twenty pages. When you review a snippet change, check where it is used before approving it — a wording that fits one article can be wrong in another.

[d360]: # 'snippet name="deleteMe"'
