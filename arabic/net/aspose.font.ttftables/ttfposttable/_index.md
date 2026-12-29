---
title: "الفئة TtfPostTable"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.TtfTables.TtfPostTable. تمثل جدول post لملف الخط TTF"
type: docs
weight: 1320
url: /ar/net/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class

يمثل جدول "post" لملف خط TTF.

```csharp
public class TtfPostTable : TtfTableBase
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [Format](../../aspose.font.ttftables/ttfposttable/format/) { get; } | يحصل على تنسيق ثابت (الإصدار) لهذا الجدول. مهمل، استخدم الخاصية [`TableFormat`](./tableformat/). |
| [HasNoPostScriptNames](../../aspose.font.ttftables/ttfposttable/hasnopostscriptnames/) { get; } | يشير إلى عدم توفير معلومات اسم PostScript للرموز في ملف الخط هذا. |
| [IsFixedPitch](../../aspose.font.ttftables/ttfposttable/isfixedpitch/) { get; } | يحصل على uint32 isFixedPitch. 0 إذا كان الخط متباعداً نسبياً، غير صفر إذا كان الخط غير متباعد نسبياً (أي ثابت العرض). |
| [ItalicAngle](../../aspose.font.ttftables/ttfposttable/italicangle/) { get; } | يحصل على italicAngle الثابت. زاوية الميلان بالدرجات. |
| [MaxMemType1](../../aspose.font.ttftables/ttfposttable/maxmemtype1/) { get; } | يحصل على uint32 maxMemType1 الحد الأقصى لاستخدام الذاكرة عندما يتم تنزيل خط TrueType كخط Type 1. |
| [MaxMemType42](../../aspose.font.ttftables/ttfposttable/maxmemtype42/) { get; } | يحصل على uint32 maxMemType42 الحد الأقصى لاستخدام الذاكرة عندما يتم تنزيل خط TrueType كخط Type 42. |
| [MinMemType1](../../aspose.font.ttftables/ttfposttable/minmemtype1/) { get; } | يحصل على uint32 minMemType1 الحد الأدنى لاستخدام الذاكرة عندما يتم تنزيل خط TrueType كخط Type 1. |
| [MinMemType42](../../aspose.font.ttftables/ttfposttable/minmemtype42/) { get; } | يحصل على uint32 minMemType42 الحد الأدنى لاستخدام الذاكرة عندما يتم تنزيل خط TrueType كخط Type 42. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | يحصل على الإزاحة من بداية sfnt. |
| [TableFormat](../../aspose.font.ttftables/ttfposttable/tableformat/) { get; } | يحصل على تنسيق ثابت (الإصدار) لهذا الجدول. استخدم الخصائص MajorNumber و MinorNUmber للكائن [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) في الترميز السداسي العشري لتحديد الإصدار المستخدم. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | إشارة إلى مستودع جدول TTF. |
| [UnderlinePosition](../../aspose.font.ttftables/ttfposttable/underlineposition/) { get; } | يحصل على قيمة underlinePosition لـ FWord. |
| [UnderlineThickness](../../aspose.font.ttftables/ttfposttable/underlinethickness/) { get; } | يحصل على قيمة underlineThickness لـ FWord. |
| static [Tag](../../aspose.font.ttftables/ttfposttable/tag/) { get; } | يحصل على علامة الجدول. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [GetAllGlyphIndexesForGlyphName](../../aspose.font.ttftables/ttfposttable/getallglyphindexesforglyphname/)(string) | يحصل على مصفوفة فهارس glyphs حسب اسم glyph. |
| [GetGlyphIndex](../../aspose.font.ttftables/ttfposttable/getglyphindex/)(string) | يحصل على فهرس glyph حسب اسم glyph. |
| [GetGlyphName](../../aspose.font.ttftables/ttfposttable/getglyphname/)(uint) | يحصل على اسم glyph حسب فهرس glyph. |

### انظر أيضًا

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


