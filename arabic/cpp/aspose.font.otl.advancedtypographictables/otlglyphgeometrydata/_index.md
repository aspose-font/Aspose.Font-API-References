---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData فئة"
linktitle: "OtlGlyphGeometryData"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData فئة. تمثّل بيانات هندسة glyph''s في C++."
type: docs
weight: 900
url: /ar/cpp/aspose.font.otl.advancedtypographictables/otlglyphgeometrydata/
---
## OtlGlyphGeometryData class


يمثل بيانات هندسة glyph.

```cpp
class OtlGlyphGeometryData : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Width](./get_width/)() const | عرض هندسة glyph |
| [get_XAdvance](./get_xadvance/)() const | تقدم glyph لمحور x |
| [get_XOffset](./get_xoffset/)() const | إزاحة x للglyph |
| [get_XPlacement](./get_xplacement/)() const | موضع x للglyph |
| [get_YAdvance](./get_yadvance/)() const | تقدم glyph لمحور y |
| [get_YOffset](./get_yoffset/)() const | إزاحة y للglyph |
| [get_YPlacement](./get_yplacement/)() const | موضع y للglyph |
| [OtlGlyphGeometryData](./otlglyphgeometrydata/)() |  |
| [set_Width](./set_width/)(int32_t) | عرض هندسة glyph |
| [set_XAdvance](./set_xadvance/)(int32_t) | تقدم glyph لمحور x |
| [set_XOffset](./set_xoffset/)(int32_t) | إزاحة x للglyph |
| [set_XPlacement](./set_xplacement/)(int32_t) | موضع x للglyph |
| [set_YAdvance](./set_yadvance/)(int32_t) | تقدم glyph لمحور y |
| [set_YOffset](./set_yoffset/)(int32_t) | إزاحة y للglyph |
| [set_YPlacement](./set_yplacement/)(int32_t) | موضع y للglyph |
## الحقول

| حقل | الوصف |
| --- | --- |
| [OffsetsResolved](./offsetsresolved/) | علامة الخدمة. ضرورية لاستبعاد حسابات متعددة لحقول XOffset/YXOffset عند تنفيذ منطق خاص لحساب هذه الإزاحات. |
| [OriginX](./originx/) | حقل الخدمة. لا يوجد في بيانات خط OTL، لكن هذه القيمة (موضع x) تُستخدم لحساب XOffset بمنطق خاص بعد تطبيق جميع عمليات البحث عن الموضع. ضروري لحساب إحداثيات glyph العلامة المرتبطة. |
| [OriginY](./originy/) | حقل الخدمة. لا يوجد في بيانات خط OTL، لكن هذه القيمة (موضع y) تُستخدم لحساب YOffset بمنطق خاص بعد تطبيق جميع عمليات البحث عن الموضع. ضروري لحساب إحداثيات glyph العلامة المرتبطة. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
