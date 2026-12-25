---
title: "Aspose::Font::TtfTables::TtfPostTable فئة"
linktitle: "TtfPostTable"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::TtfTables::TtfPostTable فئة. يمثل جدول \"post\" لملف الخط TTF في C++."
type: docs
weight: 1500
url: /ar/cpp/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class


يمثل جدول "post" لملف [Font](../../aspose.font/font/) TTF.

```cpp
class TtfPostTable : public Aspose::Font::TtfTables::TtfTableBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Format](./get_format/)() | يحصل على تنسيق ثابت (الإصدار) لهذا الجدول. مهجور، استخدم خاصية [TableFormat](../). |
| [get_HasNoPostScriptNames](./get_hasnopostscriptnames/)() | يشير إلى عدم توفير معلومات اسم PostScript للرموز في ملف الخط هذا. |
| [get_IsFixedPitch](./get_isfixedpitch/)() | يحصل على uint32 isFixedPitch. 0 إذا كان الخط متباعدًا بنسبية، غير صفر إذا كان الخط غير متباعد بنسبية (أي ثابت العرض). |
| [get_ItalicAngle](./get_italicangle/)() | يحصل على قيمة ثابتة للزاوية المائلة italicAngle بالدرجات. |
| [get_MaxMemType1](./get_maxmemtype1/)() | يحصل على uint32 maxMemType1 أقصى استخدام للذاكرة عندما يتم تنزيل خط TrueType كنوع 1 [Font](../../aspose.font/font/). |
| [get_MaxMemType42](./get_maxmemtype42/)() | يحصل على uint32 maxMemType42 أقصى استخدام للذاكرة عندما يتم تنزيل خط TrueType كنوع 42 [Font](../../aspose.font/font/). |
| [get_MinMemType1](./get_minmemtype1/)() | يحصل على uint32 minMemType1 الحد الأدنى لاستخدام الذاكرة عندما يتم تنزيل خط TrueType كنوع 1 [Font](../../aspose.font/font/). |
| [get_MinMemType42](./get_minmemtype42/)() | يحصل على uint32 minMemType42 الحد الأدنى لاستخدام الذاكرة عندما يتم تنزيل خط TrueType كنوع 42 [Font](../../aspose.font/font/). |
| [get_TableFormat](./get_tableformat/)() | يحصل على تنسيق ثابت (الإصدار) لهذا الجدول. استخدم الخصائص MajorNumber و MinorNUmber للكائن [Version16Dot16](../) في تمثيل سداسي عشري لتحديد الإصدار المستخدم. |
| static [get_Tag](./get_tag/)() | يحصل على علامة الجدول. |
| [get_UnderlinePosition](./get_underlineposition/)() | يحصل على قيمة FWord underlinePosition. |
| [get_UnderlineThickness](./get_underlinethickness/)() | يحصل على قيمة FWord underlineThickness. |
| [GetAllGlyphIndexesForGlyphName](./getallglyphindexesforglyphname/)(const System::String\&) | يحصل على مصفوفة مؤشرات glyphs حسب اسم glyph. |
| [GetGlyphIndex](./getglyphindex/)(const System::String\&) | يحصل على مؤشر glyph حسب اسم glyph. |
| [GetGlyphName](./getglyphname/)(uint32_t) | يحصل على اسم glyph حسب مؤشر glyph. |
## انظر أيضًا

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
