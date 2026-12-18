---
title: Publishing
internalDescription: How a merged change becomes visible, and what publishing does and does not cover.
tags:
  - publishing
  - readers
labels:
  - sample-content
seo:
  title: Publishing in a Document360 Lotus project
  description: How a change reaches readers, and what to check before it does.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| Publishing is the act that makes a change visible to readers. It is separate from saving and separate from review, and keeping those three apart is what lets several people work on documentation at once without readers seeing the middle of it. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxwYXRoIGQ9Ik00MCAxNTBIMzIwIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PHBhdGggZD0iTTEwMCAxNTBjMzAgMCAzMC03MCA3MC03MGg1MGM0MCAwIDQwIDcwIDcwIDcwIiBzdHJva2U9IiMzNEQzOTkiIHN0cm9rZS13aWR0aD0iNCIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+PGNpcmNsZSBjeD0iNzAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTAwIiBjeT0iMTUwIiByPSI5IiBmaWxsPSIjZmZmIiBzdHJva2U9IiM0RjQ2RTUiIHN0cm9rZS13aWR0aD0iNCIvPjxjaXJjbGUgY3g9IjI5MCIgY3k9IjE1MCIgcj0iOSIgZmlsbD0iI2ZmZiIgc3Ryb2tlPSIjNEY0NkU1IiBzdHJva2Utd2lkdGg9IjQiLz48Y2lyY2xlIGN4PSIzMjAiIGN5PSIxNTAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzRGNDZFNSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMTcwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzM0RDM5OSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PGNpcmNsZSBjeD0iMjIwIiBjeT0iODAiIHI9IjkiIGZpbGw9IiNmZmYiIHN0cm9rZT0iIzM0RDM5OSIgc3Ryb2tlLXdpZHRoPSI0Ii8+PHJlY3QgeD0iMjIyIiB5PSIzMCIgd2lkdGg9IjEwOCIgaGVpZ2h0PSIzNCIgcng9IjEwIiBmaWxsPSIjRkZGRkZGIiBzdHJva2U9IiNFMkU0RUUiLz48cGF0aCBkPSJNMjM2IDQ3bDYgNiAxMi0xMiIgc3Ryb2tlPSIjMzREMzk5IiBzdHJva2Utd2lkdGg9IjMiIGZpbGw9Im5vbmUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPjxyZWN0IHg9IjI2MiIgeT0iNDQiIHdpZHRoPSI1NCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn5qAPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

Publish sits in the top bar and publishes the **whole workspace** you have open: every pending change, made live together. It commits straight to the tracked branch, unless that branch is protected or the publish is set to go through review; then Publish opens a pull request, and the change goes live when that pull request is merged. It is not a per-article action, and that single fact shapes most of what follows.

## Before you publish

- [ ] The article says something true.
- [ ] It is in the right place in the tree.
- [ ] Links to it from other articles exist, if it replaces something.
- [ ] Links *from* it resolve.
- [ ] Anything it supersedes has been updated or removed.
- [ ] The change has been reviewed by somebody who is not you.

**The last one is the one worth protecting.** Every other item on that list can be checked by tooling eventually. "Is this true, and is it what we meant to say?" cannot, and a review culture that survives a busy week is the thing that keeps documentation trustworthy.

## Publishing several changes together

Documentation changes often come in sets: a new feature's article, the changed article that refers to it, and a navigation change that places it. Those belong together, and here they travel together whether you planned it or not.

**One publish, so readers never see the inconsistent middle.** A new article published before the page that links to it is an article nobody can find. The page linking to an article that is not there yet is worse. A workspace-wide publish removes that failure by construction — there is no way to ship one half of a change.

The Publish dialog reviews what is about to go, grouped by kind: Articles, Snippets and Glossary each have their own section, listed one by one; categories are counted under Others, and variables, tags and labels appear as counts. Each row says what changed, you can see the difference, and you can discard a single change. Anything left out is listed with its reason — most often that the file changed in Git after your edit, which the dialog offers to take.

> [!CAUTION]
> **The other side of one publish: somebody else's unfinished edit is in your publish**
>
> Everything pending in the workspace goes. Read the dialog rather than confirming it, and keep work that is not ready on a working branch instead of pending on the live one.

## What publishing does not do

| Publishing | Does not |
| :--- | :--- |
| Commits your pending changes to Git, or opens a pull request | Rewrite URLs readers already have |
| Makes your change visible and updates search | Notify readers |
| Invalidates caches | Skip a review the tracked branch requires |

**Publishing and the repository never disagree.** Publish writes the change to Git and the reader-facing site catches up with it, which is why a published change and the file in the repository are never two different pieces of content.

## Publishing at a chosen time

There is no scheduled publish in this product type. Publish goes out when you run it, or when its pull request is merged.

For a launch, the pattern that works is a working branch: write it there, review it there, and merge and publish on the day. The branch is not visible to readers, which is the whole point, and a named person with a calendar reminder does the last step.

**Decide who publishes on the day, by name, before the day.** This is the one step that cannot be arranged in advance, so it is the one that gets forgotten. "Somebody will do it at nine" is not a plan; a person who knows it is theirs is.

## After publishing

[d360]: # 'mermaid caption="What happens once a change is published."'

```mermaid
flowchart LR
  A[Published] --> B[Knowledge base site updated]
  A --> C[Search index refreshed]
  A --> D[Caches invalidated]
  B --> E[Readers see it]
```

[d360]: # "/mermaid"

If a change is published and readers still see the old version after a few minutes, that is worth reporting rather than republishing — republishing a change that already landed tells you nothing and muddies the history.

<details>
<summary>Can I unpublish something?</summary>

No. There is no unpublish in this product type: to take an article off the site you delete it, in Document360 or in Git. There is no recycle bin either, so the deletion is final in Document360 and Git history is the recovery path — which is why nothing is actually lost.

</details>

<details>
<summary>What if I publish something wrong?</summary>

Publish the correction. In a Git-backed project the previous content is never lost, so reverting is a normal operation rather than a recovery — and the record shows both what was said and that it was corrected, which is more honest than a silent fix.

</details>

[d360]: # 'snippet name="deleteMe"'
