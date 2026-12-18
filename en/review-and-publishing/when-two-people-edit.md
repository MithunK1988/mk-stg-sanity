---
title: When two people edit
internalDescription: Conflicts explained for writers — why they happen, what resolution means, how to avoid them.
tags:
  - git
  - publishing
  - writer
labels:
  - sample-content
seo:
  title: Editing conflicts in a Document360 Lotus project
  description: Why two edits can collide, what happens when they do, and how to avoid it.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| This is the one genuinely new idea the Git-backed product type asks a writer to hold, and it is smaller than its reputation. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik00MCAxNTBIMzIwIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTEwMCAxNTBjMzAgMCAzMC03MCA3MC03MGg1MGM0MCAwIDQwIDcwIDcwIDcwIiBzdHJva2U9IiM4MThDRjgiIHN0cm9rZS13aWR0aD0iNCIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PGNpcmNsZSBjeD0iNzAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTAwIiBjeT0iMTUwIiByPSI5IiBmaWxsPSIjZmZmIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIvPjxjaXJjbGUgY3g9IjI5MCIgY3k9IjE1MCIgcj0iOSIgZmlsbD0iI2ZmZiIgc3Ryb2tlPSIjNEY0NkU1IiBzdHJva2Utd2lkdGg9IjQiLz48Y2lyY2xlIGN4PSIzMjAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTcwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzgxOENGOCIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMjIwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzgxOENGOCIgc3Ryb2tlLXdpZHRoPSI0Ii8+PHJlY3QgeD0iMjIyIiB5PSIzMCIgd2lkdGg9IjEwOCIgaGVpZ2h0PSIzNCIgcng9IjEwIiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cGF0aCBkPSJNMjM2IDQ3bDYgNiAxMi0xMiIgc3Ryb2tlPSIjMzREMzk5IiBzdHJva2Utd2lkdGg9IjMiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxyZWN0IHg9IjI2MiIgeT0iNDQiIHdpZHRoPSI1NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn5SAPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

## Why it happens at all

Two people can work on the same article in two places at the same time, because the content is files and files can be copied. When both sets of work come back together, something has to decide what the article now says.

[d360]: # 'mermaid caption="The same article, two branches, two edits."'

```mermaid
flowchart TD
  A[Published article] --> B[Alex edits the intro]
  A --> C[Sam edits the same intro]
  B --> D{Both come back}
  C --> D
  D --> E[Different paragraphs: combined automatically]
  D --> F[Same paragraph: somebody chooses]
```

[d360]: # "/mermaid"

**Most of the time nothing happens at all.** Two people editing different parts of one article is combined without anybody being asked. A conflict only arises when two edits touch the same lines, which is rarer than it sounds.

## What you actually see

An incoming change from Git never replaces what you are typing. The Git status shows **Updates** instead, and nothing moves until you take them.

Taking the updates saves your work first, then merges Git's change into your draft. If the two do not overlap, that is the end of it. If they do, **Review conflicts** opens.

[d360]: # 'table fit-width="true" border="inner"'

| In the conflict review | |
| :--- | :--- |
| For each conflicting block | Keep inbound (Git), Keep yours (Document360), or Keep both — yours first |
| Changed your mind | Revert |
| Progress | "x of y", and Mark as resolved per article |
| Reading a block | Each side is shown as formatted content, the way it will read |

[d360]: # "/table"

**Nothing is lost while a conflict is unresolved.** Both versions exist, and neither is discarded until somebody answers the question. Saving and publishing are unavailable until they are resolved, which is the product refusing to let you build on an unanswered question.

Formatting-only differences are settled for you, and the screen says so. While one person is resolving an article it is locked for everybody else, who see "{name} is resolving conflicts".

## Three things that resolve without asking you

> [!CAUTION]
> **Front matter, snippets and deletions follow rules rather than your judgement**
>
> Front matter merges key by key; where both sides changed the same setting, Document360 keeps its own value, writes it on the next publish and tells you which. A snippet changed on both sides is not reviewed at all — Document360's version wins. And a snippet deleted in Git is deleted even if articles still use it.

Deleted on one side and edited on the other is the one deletion you are asked about: delete it, or keep the article.

## Avoiding most of them

[d360]: # 'multi-level-list styles="decimal,lower-alpha"'

1. **Keep changes small and merge them quickly.** The longer a branch lives, the further the published content moves underneath it.
2. **Say what you are working on.** Two writers rewriting the same page on the same afternoon is a coordination problem that no tool fixes.
3. **Prefer adding to restructuring.** A new section rarely conflicts; a reorganised page conflicts with everything.
4. **Do not reflow text you have not changed.**
   1. Re-wrapping a paragraph makes every line look edited.
   2. Two people reflowing the same file conflict on every line of it, with no actual disagreement.

[d360]: # "/multi-level-list"

**Automatic reformatting is the biggest single cause of avoidable conflicts.** An editor that re-wraps Markdown on save turns every edit into a whole-file edit. Turn it off for this repository, and most conflicts stop happening.

## Live editing and branches

Several people can work in one project at once. What keeps that workable is that each piece of work has somewhere to live — a branch — and that collisions are detected when work comes back together rather than being silently resolved in somebody's favour.

**Detection at the boundary, not inside the editor.** Two people typing in the same place at the same moment is a live-editing question. Two people having edited the same place in two branches is a conflict question. They are different problems and Document360 treats them differently.

<details>
<summary>What if I resolve it wrongly?</summary>

Publish a correction. The history holds both original versions and your resolution, so a wrong choice is recoverable in a way that an overwritten database record would not be.

</details>

<details>
<summary>Can a conflict happen in the navigation?</summary>

Yes — two people reordering the tree are both editing `d360.json`. It resolves the same way: somebody decides what the order should be. This is a good reason to make navigation changes deliberately rather than as a side effect of something else.

</details>

<details>
<summary>Do I need to understand Git to resolve one?</summary>

No. The question you are being asked is "which of these two paragraphs should the article have?", and that is an editorial question you are better placed to answer than any engineer.

</details>

[d360]: # 'snippet name="deleteMe"'
