---
title: الكتابة
tags:
  - editor
  - writer
labels:
  - sample-content
seo:
  title: الكتابة
  description: The editor, the blocks available to you, and how to reuse content.
display:
  toc: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| المحرر، والكتل المتاحة لك، وكيفية إعادة استخدام المحتوى. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxyZWN0IHg9Ijg4IiB5PSIyMiIgd2lkdGg9IjE1MCIgaGVpZ2h0PSIxNzYiIHJ4PSIxMiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iMTA2IiB5PSI0MiIgd2lkdGg9IjkwIiBoZWlnaHQ9IjEyIiByeD0iNiIgZmlsbD0iIzFGMjIzNSIvPjxyZWN0IHg9IjEwNiIgeT0iNjgiIHdpZHRoPSIxMTQiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIxMDYiIHk9IjgyIiB3aWR0aD0iMTA0IiBoZWlnaHQ9IjYiIHJ4PSIzIiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iMTA2IiB5PSI5NiIgd2lkdGg9IjExMCIgaGVpZ2h0PSI2IiByeD0iMyIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjEwNiIgeT0iMTEwIiB3aWR0aD0iNzAiIGhlaWdodD0iNiIgcng9IjMiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSIxMDYiIHk9IjEzMCIgd2lkdGg9IjExNCIgaGVpZ2h0PSIzNiIgcng9IjgiIGZpbGw9IiNDN0QyRkUiLz48cmVjdCB4PSIxMTYiIHk9IjE0MiIgd2lkdGg9IjgwIiBoZWlnaHQ9IjUiIHJ4PSIyLjUiIGZpbGw9IiNmZmYiLz48cmVjdCB4PSIxMTYiIHk9IjE1MiIgd2lkdGg9IjYwIiBoZWlnaHQ9IjUiIHJ4PSIyLjUiIGZpbGw9IiNmZmYiLz48ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyMzIgMTIwKSByb3RhdGUoMzUpIj48cmVjdCB4PSIwIiB5PSItOCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjE2IiByeD0iNCIgZmlsbD0iIzRGNDZFNSIvPjxwYXRoIGQ9Ik04MC04bDE4IDgtMTggOHoiIGZpbGw9IiMxRjIyMzUiLz48cmVjdCB4PSItMTAiIHk9Ii04IiB3aWR0aD0iMTQiIGhlaWdodD0iMTYiIHJ4PSI0IiBmaWxsPSIjQzlDQ0UwIi8+PC9nPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7inI3vuI88L3RleHQ+PC9zdmc+){width="320"} |
| --- | --- |

[d360]: # "/table"
[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r1c3=top" border="none"'

| 🖊️ **[المحرر](/v1/docs/ar/the-editor)**<br><span data-variable="editorName">{{variable.editorName}}</span>، وما يكتبه على القرص | 🧱 **[الكتل](/v1/docs/ar/blocks)**<br>كل كتلة يمكنك إضافتها، وما تصبح عليه في Markdown | ♻️ **[إعادة الاستخدام](/v1/docs/ar/reuse)**<br>المقتطفات والمتغيرات ومصطلحات المسرد |
| --- | --- | --- |

[d360]: # "/table"
[d360]: # 'heading id="one-thing-worth-knowing-before-you-start"'

## أمر واحد يجدر معرفته قبل أن تبدأ

[d360]: # "/heading"

مقالتك عبارة عن ملف Markdown، والكتل التي تُدرجها تُكتب في ذلك الملف بصيغة محددة. لست مضطرًا إلى التفكير في ذلك — ولكن عندما تطّلع على الفرق، أو تعدّل ملفًا خارج البوابة، فمن المفيد أن تعرف أن هذه الصيغة مقصودة، وأن الحفاظ عليها هو ما يمنع المحرر من إعادة كتابة ملفك لاحقًا.

> [!NOTE]
> **اكتب في المحرر، واقرأ Markdown عندما يساورك الفضول**
>
> لا يحتاج أحد إلى تعلّم الصياغة لاستخدام هذا المنتج. والسبب في أن هذه الصفحات تعرضها أصلًا هو أنك سترى في مشروع مدعوم بـ Git فرقًا في مرحلة ما، والفرق غير المشروح يبعث على القلق.

[d360]: # 'heading id="the-shape-of-an-article"'

## بنية المقالة

[d360]: # "/heading"

كل مقالة تتكوّن من البيانات الوصفية التمهيدية، ثم المحتوى:

```markdown
---
title: The article's title
tags:
  - writer
---

Content starts here.
```

تحمل البيانات الوصفية التمهيدية البيانات الوصفية — العنوان، والوسوم، وتحسين محركات البحث، وخيارات العرض. راجع Front matter للاطلاع على المجموعة الكاملة من المفاتيح.

[d360]: # 'snippet name="deleteMe"'
