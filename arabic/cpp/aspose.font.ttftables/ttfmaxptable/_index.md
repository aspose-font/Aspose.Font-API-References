---
title: "Aspose::Font::TtfTables::TtfMaxpTable class"
linktitle: "TtfMaxpTable"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::TtfTables::TtfMaxpTable class. يمثل جدول \"maxp\" لملف خط TTF في C++."
type: docs
weight: 1200
url: /ar/cpp/aspose.font.ttftables/ttfmaxptable/
---
## TtfMaxpTable class


يمثل جدول "maxp" لملف الخط TTF [Font](../../aspose.font/font/).

```cpp
class TtfMaxpTable : public Aspose::Font::TtfTables::TtfTableBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_MaxComponentContours](./get_maxcomponentcontours/)() const | يحصل على uint16 maxComponentContours للمنحنيات في الحرف المركب. |
| [get_MaxComponentDepth](./get_maxcomponentdepth/)() const | يحصل على uint16 maxComponentDepth مستويات التكرار، يُضبط إلى 0 إذا كان الخط يحتوي فقط على حروف بسيطة. |
| [get_MaxComponentElements](./get_maxcomponentelements/)() const | يحصل على uint16 maxComponentElements عدد الحروف المشار إليها على المستوى الأعلى. |
| [get_MaxComponentPoints](./get_maxcomponentpoints/)() const | يحصل على uint16 maxComponentPoints نقاط في الحرف المركب. |
| [get_MaxContours](./get_maxcontours/)() const | يحصل على uint16 maxContours منحنيات في الحرف غير المركب. |
| [get_MaxFunctionDefs](./get_maxfunctiondefs/)() const | يحصل على uint16 maxFunctionDefs عدد الـ FDEFs. |
| [get_MaxInstructionDefs](./get_maxinstructiondefs/)() const | يحصل على uint16 maxInstructionDefs عدد الـ IDEFs. |
| [get_MaxPoints](./get_maxpoints/)() const | يحصل على uint16 maxPoints نقاط في الحرف غير المركب. |
| [get_MaxSizeOfInstructions](./get_maxsizeofinstructions/)() const | يحصل على uint16 maxSizeOfInstructions عدد البايتات لتعليمات الحرف. |
| [get_MaxStackElements](./get_maxstackelements/)() const | يحصل على uint16 maxStackElements أقصى عمق للمكدس. |
| [get_MaxStorage](./get_maxstorage/)() const | يحصل على uint16 maxStorage عدد مواقع منطقة التخزين. |
| [get_MaxTwilightPoints](./get_maxtwilightpoints/)() const | يحصل على uint16 maxTwilightPoints نقاط تُستخدم في منطقة الشفق (Z0). |
| [get_MaxZones](./get_maxzones/)() const | يحصل على uint16 maxZones مُعيّن إلى 2. |
| [get_NumGlyphs](./get_numglyphs/)() const | يحصل على uint16 numGlyphs عدد الحروف في [Font](../../aspose.font/font/). |
| [get_TableVersion](./get_tableversion/)() const | يحصل على نسخة التنسيق. استخدم الخصائص MajorNumber و MinorNUmber للكائن [Version16Dot16](../) في التدوين السداسي عشري لتحديد النسخة المستخدمة. |
| static [get_Tag](./get_tag/)() | يحصل على علامة الجدول. |
| [get_Version](./get_version/)() const | يحصل على نسخة ثابتة 0x00010000 إذا (النسخة 1.0). مهجّرة، استخدم خاصية [TableVersion](../) بدلاً من ذلك. |
## انظر أيضًا

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
