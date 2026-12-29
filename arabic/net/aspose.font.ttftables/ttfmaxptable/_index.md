---
title: "الفئة TtfMaxpTable"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.TtfTables.TtfMaxpTable. تمثل جدول maxp لملف الخط TTF."
type: docs
weight: 1210
url: /ar/net/aspose.font.ttftables/ttfmaxptable/
---
## TtfMaxpTable class

يمثل جدول "maxp" لملف خط TTF.

```csharp
public class TtfMaxpTable : TtfTableBase
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [MaxComponentContours](../../aspose.font.ttftables/ttfmaxptable/maxcomponentcontours/) { get; } | يحصل على uint16 maxComponentContours (عدد الخطوط) في الحرف المركب. |
| [MaxComponentDepth](../../aspose.font.ttftables/ttfmaxptable/maxcomponentdepth/) { get; } | يحصل على uint16 maxComponentDepth (مستويات التكرار)، يُضبط على 0 إذا كان الخط يحتوي فقط على حروف بسيطة. |
| [MaxComponentElements](../../aspose.font.ttftables/ttfmaxptable/maxcomponentelements/) { get; } | يحصل على uint16 maxComponentElements (عدد الحروف المشار إليها في المستوى العلوي). |
| [MaxComponentPoints](../../aspose.font.ttftables/ttfmaxptable/maxcomponentpoints/) { get; } | يحصل على uint16 maxComponentPoints (عدد النقاط) في الحرف المركب. |
| [MaxContours](../../aspose.font.ttftables/ttfmaxptable/maxcontours/) { get; } | يحصل على uint16 maxContours (عدد الخطوط) في الحرف غير المركب. |
| [MaxFunctionDefs](../../aspose.font.ttftables/ttfmaxptable/maxfunctiondefs/) { get; } | يحصل على uint16 maxFunctionDefs (عدد تعريفات الدوال FDEFs). |
| [MaxInstructionDefs](../../aspose.font.ttftables/ttfmaxptable/maxinstructiondefs/) { get; } | يحصل على uint16 maxInstructionDefs (عدد تعريفات التعليمات IDEFs). |
| [MaxPoints](../../aspose.font.ttftables/ttfmaxptable/maxpoints/) { get; } | يحصل على نقاط uint16 maxPoints في الحرف غير المركب. |
| [MaxSizeOfInstructions](../../aspose.font.ttftables/ttfmaxptable/maxsizeofinstructions/) { get; } | يحصل على عدد بايتات uint16 maxSizeOfInstructions لتعليمات الحرف. |
| [MaxStackElements](../../aspose.font.ttftables/ttfmaxptable/maxstackelements/) { get; } | يحصل على الحد الأقصى لعمق المكدس uint16 maxStackElements. |
| [MaxStorage](../../aspose.font.ttftables/ttfmaxptable/maxstorage/) { get; } | يحصل على عدد مواقع مساحة التخزين uint16 maxStorage. |
| [MaxTwilightPoints](../../aspose.font.ttftables/ttfmaxptable/maxtwilightpoints/) { get; } | يحصل على نقاط uint16 maxTwilightPoints المستخدمة في منطقة الشفق (Z0). |
| [MaxZones](../../aspose.font.ttftables/ttfmaxptable/maxzones/) { get; } | يحصل على عدد المناطق uint16 maxZones المحدد إلى 2. |
| [NumGlyphs](../../aspose.font.ttftables/ttfmaxptable/numglyphs/) { get; } | يحصل على عدد الحروف uint16 numGlyphs في الخط. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | يحصل على الإزاحة من بداية sfnt. |
| [TableVersion](../../aspose.font.ttftables/ttfmaxptable/tableversion/) { get; } | يحصل على إصدار التنسيق. استخدم الخصائص MajorNumber و MinorNUmber للكائن [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) في التدوين السداسي عشري لتحديد الإصدار المستخدم. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | إشارة إلى مستودع جدول TTF. |
| [Version](../../aspose.font.ttftables/ttfmaxptable/version/) { get; } | يحصل على الإصدار الثابت 0x00010000 إذا (الإصدار 1.0). مهجور، استخدم الخاصية [`TableVersion`](./tableversion/) بدلاً من ذلك. |
| static [Tag](../../aspose.font.ttftables/ttfmaxptable/tag/) { get; } | يحصل على علامة الجدول. |

### انظر أيضًا

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


