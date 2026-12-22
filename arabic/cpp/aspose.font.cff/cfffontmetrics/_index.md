---
title: "فئة Aspose::Font::Cff::CffFontMetrics"
linktitle: "CffFontMetrics"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::Cff::CffFontMetrics. تمثل مقاييس خط CFF في C++."
type: docs
weight: 300
url: /ar/cpp/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class


تمثل مقاييس الخط CFF [Font](../../aspose.font/font/).

```cpp
class CffFontMetrics : public Aspose::Font::FontMetrics
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Ascender](./get_ascender/)() override | يحصل على قيمة Ascender. |
| [get_Descender](./get_descender/)() override | يحصل على قيمة Descender. |
| [get_FontBBox](./get_fontbbox/)() override | يحصل على قيمة [FontBBox](../../aspose.font/fontbbox/). |
| [get_FontMatrix](./get_fontmatrix/)() override | يحصل على قيمة FontMatrix. |
| [get_UnitsPerEM](./get_unitsperem/)() override | يحصل على قيمة UnitsPerEM. |
| [GetFontMatrixForGlyph](./getfontmatrixforglyph/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | يحسب مصفوفة التحويل للرمز المحدد بالمعرّف. |
| [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | يرجع عرض الرمز. قد يتم تجاوزها بواسطة وراثي ترميز الخط [Font](../../aspose.font/font/) المحدد. |
| [MeasureString](./measurestring/)(const System::String\&, double) override | يقيس السلسلة ويعيد عرض السلسلة. |
| [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) override | يضبط عرض glyph. |
## انظر أيضًا

* Class [FontMetrics](../../aspose.font/fontmetrics/)
* Namespace [Aspose::Font::Cff](../)
* Library [Aspose.Font for C++](../../)
