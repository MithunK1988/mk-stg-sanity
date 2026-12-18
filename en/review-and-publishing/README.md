---
type: page
title: Review and publishing
icon: 🚦
tags:
  - git
  - publishing
labels:
  - sample-content
seo:
  title: Review and publishing in a Document360 Lotus project
  description: Branches, review, publishing, and what happens when two people edit at once.
display:
  toc: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| This is the part of the product that differs most from the editor-first product type, and the part worth understanding properly. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik00MCAxNTBIMzIwIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTEwMCAxNTBjMzAgMCAzMC03MCA3MC03MGg1MGM0MCAwIDQwIDcwIDcwIDcwIiBzdHJva2U9IiNGNTlFMEIiIHN0cm9rZS13aWR0aD0iNCIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PGNpcmNsZSBjeD0iNzAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTAwIiBjeT0iMTUwIiByPSI5IiBmaWxsPSIjZmZmIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIvPjxjaXJjbGUgY3g9IjI5MCIgY3k9IjE1MCIgcj0iOSIgZmlsbD0iI2ZmZiIgc3Ryb2tlPSIjNEY0NkU1IiBzdHJva2Utd2lkdGg9IjQiLz48Y2lyY2xlIGN4PSIzMjAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTcwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iI0Y1OUUwQiIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMjIwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iI0Y1OUUwQiIgc3Ryb2tlLXdpZHRoPSI0Ii8+PHJlY3QgeD0iMjIyIiB5PSIzMCIgd2lkdGg9IjEwOCIgaGVpZ2h0PSIzNCIgcng9IjEwIiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cGF0aCBkPSJNMjM2IDQ3bDYgNiAxMi0xMiIgc3Ryb2tlPSIjMzREMzk5IiBzdHJva2Utd2lkdGg9IjMiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxyZWN0IHg9IjI2MiIgeT0iNDQiIHdpZHRoPSI1NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn5qmPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r1c3=top" border="none"'

| 🌿 **[Branches and review](branches-and-review.md)**<br>Where your work lives before it is published | 🚀 **[Publishing](publishing.md)**<br>How a change reaches readers | 🔀 **[When two people edit](when-two-people-edit.md)**<br>Conflicts, and why they are not a failure |
| --- | --- | --- |

[d360]: # "/table"

## The shape of it

[d360]: # 'mermaid caption="Writing, review and publishing are three separate acts."'

```mermaid
flowchart LR
  A[Write on a branch] --> B[Save to branch: a commit]
  B --> C[Review]
  C --> D[Merge]
  D --> E[Publish]
  E --> F[Readers]
```

[d360]: # "/mermaid"

> [!IMPORTANT]
> **Saving is not publishing**
>
> In an editor-first product the two can be the same moment. Here, Save keeps a draft in Document360, Save to branch puts your work in the repository, and readers see nothing until it is published. Everything in this section is about the distance between those two events, which is deliberate — it is where review happens.

## Why a branch

Because a change that is not finished still needs saving. A branch lets you save a half-written article without that half-written article being visible to anybody who is not looking for it.

**Every writer sees which branch they are on.** The branch is not hidden from people who would rather not think about Git. It is shown because knowing where your work is, is part of knowing whether it is safe.

[d360]: # 'snippet name="deleteMe"'
