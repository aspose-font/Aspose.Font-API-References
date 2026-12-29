---
title: "Aspose::Font::Ttf::TtfFontMetrics class"
linktitle: "TtfFontMetrics"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Ttf::TtfFontMetrics class. يمثل مقاييس خط TTF في C++."
type: docs
weight: 700
url: /ar/cpp/aspose.font.ttf/ttffontmetrics/
---
## TtfFontMetrics class


يمثل مقاييس خط TTF [Font](../../aspose.font/font/).

```cpp
class TtfFontMetrics : public Aspose::Font::FontMetrics
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Ascender](./get_ascender/)() override | يحصل على قيمة الصعود. |
| [get_Descender](./get_descender/)() override | يحصل على قيمة النزول. |
| [get_FontBBox](./get_fontbbox/)() override | يحصل على قيمة [FontBBox](../../aspose.font/fontbbox/). |
| [get_FontMatrix](./get_fontmatrix/)() override | يحصل على قيمة [FontBBox](../../aspose.font/fontbbox/). |
| [get_LineGap](./get_linegap/)() override | يحصل على قيمة LineGap. |
| [get_TypoAscender](./get_typoascender/)() override | يحصل على قيمة TypoAscender. |
| [get_TypoDescender](./get_typodescender/)() override | يحصل على قيمة TypoDescender. |
| [get_TypoLineGap](./get_typolinegap/)() override | يحصل على قيمة TypoLineGap. |
| [get_UnitsPerEM](./get_unitsperem/)() override | يحصل على قيمة UnitsPerEM. |
| [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | يرجع عرض الرموز حسب معرّف الرمز. |
| [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | يرجع قيمة kerning للزوج من glyphs. |
| [MeasureString](./measurestring/)(const System::String\&, double) override | يقيس السلسلة ويعيد عرض السلسلة. |
| [MeasureString](./measurestring/)(const System::ArrayPtr\<uint32_t\>\&, double) | يقيس النص الممثل كمصفوفة من رموز الأحرف ويعيد عرض السلسلة. |
| [set_Ascender](./set_ascender/)(double) override | يحصل على قيمة الصعود. |
| [set_Descender](./set_descender/)(double) override | يحصل على قيمة النزول. |
| [set_TypoAscender](./set_typoascender/)(double) override | يحصل على قيمة TypoAscender. |
| [set_TypoDescender](./set_typodescender/)(double) override | يحصل على قيمة TypoDescender. |
| [set_UnitsPerEM](./set_unitsperem/)(uint32_t) override | يحصل على قيمة UnitsPerEM. |
| [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) override | يضبط عرض glyph. |
## انظر أيضًا

* Class [FontMetrics](../../aspose.font/fontmetrics/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
