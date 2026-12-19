---
title: ما هو مشروع Lotus في Document360
tags:
  - getting-started
  - git
  - writer
labels:
  - sample-content
seo:
  title: ما هو مشروع Lotus في Document360
  description: Git as the source of truth, and what that changes for a writer.
display:
  toc: true
  outline: true
---

[d360]: # 'table fit-width="true" col-widths="3,2" header="none" cell-valign="r1c1=middle;r1c2=middle" border="none"'

| <span data-variable="platformName">{{variable.platformName}}</span> لديه نوعان من المنتجات. هذا المشروع هو النوع المدعوم بـ Git. | ![](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIzNjAiIGhlaWdodD0iMjIwIiB2aWV3Qm94PSIwIDAgMzYwIDIyMCI+PHJlY3Qgd2lkdGg9IjM2MCIgaGVpZ2h0PSIyMjAiIHJ4PSIxOCIgZmlsbD0iI0Y0RjVGQiIvPjxyZWN0IHg9IjM2IiB5PSI0NCIgd2lkdGg9IjExMiIgaGVpZ2h0PSIxMzIiIHJ4PSIxMiIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjRTJFNEVFIi8+PHJlY3QgeD0iNTIiIHk9IjY0IiB3aWR0aD0iNjAiIGhlaWdodD0iOSIgcng9IjQuNSIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjUyIiB5PSI4MiIgd2lkdGg9IjgwIiBoZWlnaHQ9IjkiIHJ4PSI0LjUiIGZpbGw9IiNFMkU0RUUiLz48cmVjdCB4PSI1MiIgeT0iMTAwIiB3aWR0aD0iNzAiIGhlaWdodD0iOSIgcng9IjQuNSIgZmlsbD0iI0UyRTRFRSIvPjxyZWN0IHg9IjUyIiB5PSIxMTgiIHdpZHRoPSI1MiIgaGVpZ2h0PSI5IiByeD0iNC41IiBmaWxsPSIjRTJFNEVFIi8+PHJlY3QgeD0iNTIiIHk9IjEzNiIgd2lkdGg9Ijc2IiBoZWlnaHQ9IjkiIHJ4PSI0LjUiIGZpbGw9IiNFMkU0RUUiLz48Y2lyY2xlIGN4PSI1MiIgY3k9IjE2MCIgcj0iNSIgZmlsbD0iIzRGNDZFNSIvPjxwYXRoIGQ9Ik0xNjAgOThoNDBNMjAwIDk4bC04LTV2MTB6TTIwMCAxMjRoLTQwTTE2MCAxMjRsOC01djEweiIgc3Ryb2tlPSIjQzlDQ0UwIiBzdHJva2Utd2lkdGg9IjIuNSIgZmlsbD0iI0M5Q0NFMCIvPjxyZWN0IHg9IjIxMiIgeT0iNjIiIHdpZHRoPSIxMTIiIGhlaWdodD0iOTYiIHJ4PSIyMiIgZmlsbD0iIzRGNDZFNSIvPjxwYXRoIGQ9Ik0yNDQgMTEycTI0LTMwIDQ4IDBxLTI0IDMyLTQ4IDB6IiBmaWxsPSIjZmZmIi8+PHBhdGggZD0iTTI2OCA5MnExNiAyMCAwIDQwcS0xNi0yMCAwLTQweiIgZmlsbD0iI0M3RDJGRSIvPjxjaXJjbGUgY3g9IjMxNCIgY3k9IjQ2IiByPSIzNCIgZmlsbD0iI0ZGRkZGRiIgc3Ryb2tlPSIjQzdEMkZFIiBzdHJva2Utd2lkdGg9IjMiLz48dGV4dCB4PSIzMTQiIHk9IjU5IiBmb250LXNpemU9IjM2IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmb250LWZhbWlseT0iJ1NlZ29lIFVJIEVtb2ppJywnQXBwbGUgQ29sb3IgRW1vamknLCdOb3RvIENvbG9yIEVtb2ppJyxzYW5zLXNlcmlmIj7wn4yxPC90ZXh0Pjwvc3ZnPg==){width="320"} |
| --- | --- |

[d360]: # "/table"

|  | <span data-variable="productType">{{variable.productType}}</span> | <span data-variable="siblingType">{{variable.siblingType}}</span> |
| :--- | :--- | :--- |
| مصدر الحقيقة | مستودع Git | Document360 |
| المقالة هي | ملف Markdown | سجل في Document360 |
| ترتيب الصفحات | ملف بيان في المستودع | مرتبة في البوابة |
| كائنات إعادة الاستخدام | ملفات ضمن `.document360/` | سجلات في البوابة |
| التحرير | <span data-variable="editorName">{{variable.editorName}}</span>، أو أي محرر تفضله | <span data-variable="editorName">{{variable.editorName}}</span> |

كلاهما مدعوم، ولا يُعد أيٌّ منهما مسار ترحيل إلى الآخر.

## ما المقصود فعليًا بـ "مصدر الحقيقة"

ثلاث نتائج، وهذا كل ما في الأمر:

[d360]: # 'table fit-width="true" header="none" cell-valign="r1c1=top;r1c2=top;r1c3=top" border="none"'

| 1️⃣ **الملفات هي المحتوى.**<br>ليست نسخة منه ولا تصديرًا له. إذا استنسخت المستودع، فستمتلك الوثائق. | 2️⃣ **السجل هو سجل Git.**<br>من غيّر ماذا ومتى، يظهر في سجل الالتزامات — وهو السجل نفسه الذي يعرف مهندسوكم بالفعل كيفية قراءته. | 3️⃣ **أي شيء يمكنه تحرير ملف نصي يمكنه تحرير وثائقك.**<br>البوابة أو محررك الخاص أو نص برمجي أو طلب سحب من أحد الزملاء. |
| --- | --- | --- |

[d360]: # "/table"

**Markdown هو الصيغة المخزنة، وليس تصديرًا.** الملف الموجود على القرص هو ما يقرأه <span data-variable="platformName">{{variable.platformName}}</span> ويكتبه. لا توجد نسخة منفصلة في قاعدة بيانات يُنشأ منها Markdown، وهذا ما يجعل المستودع جديرًا بالثقة بوصفه مصدرًا للحقيقة.

## لمن يناسب هذا

[d360]: # "tabs"

<details>
<summary>يناسبك نوع المنتج هذا إذا</summary>

- توجد مستنداتك بجانب التعليمات البرمجية التي تتغير معها
- يساهم المهندسون، أو ينبغي لهم ذلك
- تريد أن تبدو المراجعة كمراجعة التعليمات البرمجية
- لديك بالفعل تكامل مستمر تريد أن تمر مستنداتك عبره

</details>

<details>
<summary>قد يكون النوع الآخر أنسب لك إذا</summary>

- لا يريد كتّابك رؤية مستودع على الإطلاق
- يكتب فريق مستندات المحتوى بالكامل
- تريد أن تبدو الموافقة كحالة في سير عمل
- ليست لديك ممارسة Git يمكنك البناء عليها

</details>

[d360]: # "/tabs"

## ما الذي لا يغيّره

**ستظل تحصل على موقع قاعدة معرفية وبحث وفئات وعلامات تبويب وتعليقات.** يغيّر دعم Git مكان تخزين المحتوى، لكنه لا يقلل مما يحصل عليه القرّاء — فالمنتج الموجّه إلى القارئ هو نفسه. راجع [قرّاؤك](/v1/docs/ar/your-readers).

## المفاضلة بصراحة

يضيف المستودع مفاهيم لم يكن الكاتب بحاجة إليها من قبل: الفروع وعمليات الدمج والتعارض العرضي. يخفي <span data-variable="platformName">{{variable.platformName}}</span> معظم ذلك عن الأشخاص الذين يريدون إخفاءه، ويتناول باقي هذا القسم الأجزاء التي تصل إليك فعلًا.

> [!CAUTION]
> **يحتوي المشروع المدعوم بـ Git على وضع فشل جديد فعلًا**
>
> أن يحرر شخصان الصفحة نفسها في مكانين مختلفين، وهو أمر لا يمكن أن يحدث في منتج تكون الأولوية فيه للمحرر. تتناول صفحة [عندما يحرر شخصان](/v1/docs/ar/when-two-people-edit) ذلك، ومن المفيد قراءتها قبل حدوثه لا بعده.

[d360]: # 'snippet name="deleteMe"'
