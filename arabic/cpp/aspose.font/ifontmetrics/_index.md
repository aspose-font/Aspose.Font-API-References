---
title: "Aspose::Font::IFontMetrics فئة"
linktitle: "IFontMetrics"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::IFontMetrics فئة. يعرّف واجهة لأدوات قياس Font في C++."
type: docs
weight: 1600
url: /ar/cpp/aspose.font/ifontmetrics/
---
## IFontMetrics class


يعرّف واجهة لأدوات قياس [Font](../font/)

```cpp
class IFontMetrics : public virtual System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [get_Ascender](./get_ascender/)() | يحصل على قيمة الصاعد لـ [Font](../font/) بوحدات الخط. |
| virtual [get_Descender](./get_descender/)() | يحصل على قيمة النازل لـ [Font](../font/) بوحدات الخط. |
| virtual [get_FontBBox](./get_fontbbox/)() | يحصل على صندوق الحد لـ [Font](../font/). |
| virtual [get_FontMatrix](./get_fontmatrix/)() | يحصل على مصفوفة التحويل لـ [Font](../font/). |
| virtual [get_IsFixedPitch](./get_isfixedpitch/)() | صحيح، إذا كان [Font](../font/) أحادي العرض. |
| virtual [get_LineGap](./get_linegap/)() | يحصل على قيمة LineGap لـ [Font](../font/) بوحدات [Font](../font/). |
| virtual [get_TypoAscender](./get_typoascender/)() | يحصل على قيمة الصاعد الطباعي لـ [Font](../font/) بوحدات الخط. |
| virtual [get_TypoDescender](./get_typodescender/)() | يحصل على قيمة النازل الطباعي لـ [Font](../font/) بوحدات [Font](../font/). |
| virtual [get_TypoLineGap](./get_typolinegap/)() | يحصل على قيمة LineGap الطباعي لـ [Font](../font/) بوحدات [Font](../font/). |
| virtual [get_UnitsPerEM](./get_unitsperem/)() | يحصل على الوحدات لكل إيم. |
| virtual [GetAscender](./getascender/)(double) | يعيد قيمة الصاعد لحجم [Font](../font/) محدد. |
| virtual [GetDescender](./getdescender/)(double) | يعيد قيمة النازل لحجم [Font](../font/) محدد. |
| virtual [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | يعيد صندوق حد الحرف. |
| virtual [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | يعيد عرض الحرف. |
| virtual [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | يرجع قيمة kerning للزوج من glyphs. |
| virtual [GetTypoAscender](./gettypoascender/)(double) | يعيد الصاعد الطباعي لحجم [Font](../font/) محدد. |
| virtual [GetTypoDescender](./gettypodescender/)(double) | يعيد النازل الطباعي لحجم [Font](../font/) محدد. |
| virtual [GetTypoLineGap](./gettypolinegap/)(double) | يعيد الفجوة الخطية لحجم [Font](../font/) محدد. |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | يقيس السلسلة ويعيد عرض السلسلة. |
| virtual [set_Ascender](./set_ascender/)(double) | يحصل على قيمة الصاعد لـ [Font](../font/) بوحدات الخط. |
| virtual [set_Descender](./set_descender/)(double) | يحصل على قيمة النازل لـ [Font](../font/) بوحدات الخط. |
| virtual [set_TypoAscender](./set_typoascender/)(double) | يحصل على قيمة الصاعد الطباعي لـ [Font](../font/) بوحدات الخط. |
| virtual [set_TypoDescender](./set_typodescender/)(double) | يحصل على قيمة النازل الطباعي لـ [Font](../font/) بوحدات [Font](../font/). |
| virtual [set_UnitsPerEM](./set_unitsperem/)(uint32_t) | يحصل على الوحدات لكل إيم. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | يضبط عرض glyph. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
