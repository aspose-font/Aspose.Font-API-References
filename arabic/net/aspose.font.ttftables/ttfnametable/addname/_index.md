---
title: "TtfNameTable.AddName"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "TtfNameTable method. يضيف مدخلاً إلى الجدول. فئة بيانات السلسلة المراد إضافتها محددة بواسطة معامل name"
type: docs
weight: 20
url: /ar/net/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable.AddName method

يضيف مدخلاً إلى الجدول. فئة بيانات السلسلة التي ستُضاف محددة بواسطة المعامل *name*.

```csharp
public void AddName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, 
    string name)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| nameId | NameId | معرف الاسم، فئة السلسلة المنطقية، المحددة بواسطة تعداد [`NameId`](../../ttfnametable.nameid/) |
| platformId | PlatformId | معرف المنصة |
| platformSpecificId | Int32 | معرف الترميز الخاص بالمنصة. يرجى استخدام قيمة من أحد هذه التعدادات - [`UnicodePlatformSpecificId`](../../ttfnametable.unicodeplatformspecificid/), [`MacPlatformSpecificId`](../../ttfnametable.macplatformspecificid/), [`MSPlatformSpecificId`](../../ttfnametable.msplatformspecificid/). يتم تحديد أي تعداد يُستخدم بناءً على السياق (*platformId* parameter) |
| languageId | Int32 | معرف اللغة. يرجى استخدام قيمة من تعداد [`MSLanguageId`](../../ttfnametable.mslanguageid/) أو تعداد [`MacLanguageId`](../../ttfnametable.maclanguageid/) حسب السياق، المحدد بواسطة معامل *platformId*. |
| name | سلسلة | بيانات السلسلة الفعلية |

### انظر أيضًا

* enum [NameId](../../ttfnametable.nameid/)
* enum [PlatformId](../../ttfnametable.platformid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


