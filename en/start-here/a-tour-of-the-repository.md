---
title: A tour of the repository
internalDescription: Every file and folder in a Lotus docs root, and what reads or writes each one.
tags:
  - getting-started
  - git
  - structure
labels:
  - sample-content
seo:
  title: A tour of a Document360 Lotus repository
  description: What every file and folder in your docs root is for.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| This is what your documentation looks like on disk. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxyZWN0IHg9IjM2IiB5PSI0NCIgd2lkdGg9IjExMiIgaGVpZ2h0PSIxMzIiIHJ4PSIxMiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iNTIiIHk9IjY0IiB3aWR0aD0iNjAiIGhlaWdodD0iOSIgcng9IjQuNSIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjUyIiB5PSI4MiIgd2lkdGg9IjgwIiBoZWlnaHQ9IjkiIHJ4PSI0LjUiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSI1MiIgeT0iMTAwIiB3aWR0aD0iNzAiIGhlaWdodD0iOSIgcng9IjQuNSIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjUyIiB5PSIxMTgiIHdpZHRoPSI1MiIgaGVpZ2h0PSI5IiByeD0iNC41IiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iNTIiIHk9IjEzNiIgd2lkdGg9Ijc2IiBoZWlnaHQ9IjkiIHJ4PSI0LjUiIGZpbGw9IiNFMkU0RUUiLz48Y2lyY2xlIGN4PSI1MiIgY3k9IjE2MCIgcj0iNSIgZmlsbD0iIzM0RDM5OSIvPjxwYXRoIGQ9Ik0xNjAgOThoNDBNMjAwIDk4bC04LTV2MTB6TTIwMCAxMjRoLTQwTTE2MCAxMjRsOC01djEweiIgc3Ryb2tlPSIjQzlDQ0UwIiBzdHJva2Utd2lkdGg9IjIuNSIgZmlsbD0iI0M5Q0NFMCIvPjxyZWN0IHg9IjIxMiIgeT0iNjIiIHdpZHRoPSIxMTIiIGhlaWdodD0iOTYiIHJ4PSIyMiIgZmlsbD0iIzRGNDZFNSIvPjxwYXRoIGQ9Ik0yNDQgMTEycTI0LTMwIDQ4IDBxLTI0IDMyLTQ4IDB6IiBmaWxsPSIjZmZmIi8+PHBhdGggZD0iTTI2OCA5MnExNiAyMCAwIDQwcS0xNi0yMCAwLTQweiIgZmlsbD0iI0M3RDJGRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn5eC77iPPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

Your docs root is the folder the project is configured to read — `docs/` in this example.

```text
docs/
├── d360.json                    the navigation manifest
├── .document360/                reuse objects, committed with the content
│   ├── tags.json
│   ├── labels.json
│   ├── variables.json
│   └── snippets/
│       └── global/
│           └── <name>.md
└── en/                          one folder per language
    ├── <category>/
    │   ├── README.md            the category's own page
    │   └── <article>.md
    └── api-reference/           API reference storage, where a project has one
        └── <slug>/
            ├── README.md
            └── openapi.yaml
```

## `d360.json`

The manifest that places every page in the tree. **Order in the file is order in the navigation.**

```json
{
  "serializerVersion": 1,
  "languages": [{ "code": "en", "default": true }],
  "nodes": [
    {
      "paths": [{ "langs": ["en"], "path": "start-here/README.md" }],
      "children": [
        { "paths": [{ "langs": ["en"], "path": "start-here/your-first-change.md" }] }
      ]
    }
  ]
}
```

Each node carries `paths`, which maps languages to a language-relative file path, and an optional `children`. A node with children is a category; a node without is an article.

> [!IMPORTANT]
> **Moving a page in the navigation is an edit to this file, not a move on disk**
>
> The file's location and its position in the tree are separate facts. You can reorder the whole knowledge base without renaming a single file — and that also means a file renamed on disk must be renamed here, or it leaves the tree.

## `.document360/`

Your reuse objects, stored as files so they are versioned and reviewed like everything else.

[d360]: # 'table fit-width="true" border="inner"'

| File | Holds |
| :--- | :--- |
| `tags.json` | Tag groups and tags |
| `labels.json` | Label groups and labels |
| `variables.json` | Variables and their values |
| `snippets/global/<name>.md` | A snippet, one file each |

[d360]: # "/table"

Catalogue entries carry no `guid`. The import merge matches a tag or a label by its `uniqueId`, a tag group or label group by its name, and a variable by its name.

**The glossary is here too, shaped differently.** Tags, labels and variables are catalogue files; a glossary term is one Markdown file per term, in the workspace's glossary folder, with the term and its aliases in front matter and the definition in the body. Like the catalogues, it syncs both ways.

## `en/`, and the language folders

Every piece of content sits under a language folder. `en/` here, and a sibling folder per additional language, each holding the same paths.

## Categories and `README.md`

A folder is a category, and its `README.md` is the category's own page. The `type` in that file's front matter says what kind of category it is:

| `type` | The category page is |
| :--- | :--- |
| `page` | A page with its own content |
| `index` | A page that links straight to its first article |
| *absent* | A plain folder with no page of its own |

## `api-reference/`

Where a project has an API reference, it lives in `api-reference/<slug>/` as a `README.md` plus exactly one spec file.

**`api-reference/` is storage, not a position.** Where the reference *appears* is decided by `d360.json`, like everything else. The folder's name says what the content is, not where readers find it — so an API reference can sit anywhere in your navigation, including in the middle of your guides.

## What you will not find

- No build output. The knowledge base site is generated by <span data-variable="platformName">{{variable.platformName}}</span>, not committed.
- No database export. The files are the content.
- No lock file or index that you have to keep in step by hand.

[d360]: # 'snippet name="deleteMe"'
