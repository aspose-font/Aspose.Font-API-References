---
title: "Aspose::Font::FontMetrics sınıfı"
linktitle: "FontMetrics"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::FontMetrics sınıfı. C++'da Font ölçümlerini temsil eder."
type: docs
weight: 800
url: /tr/cpp/aspose.font/fontmetrics/
---
## FontMetrics class


Temsil eder [Font](../font/) ölçümlerini.

```cpp
class FontMetrics : public Aspose::Font::IFontMetrics
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Ascender](./get_ascender/)() override | Ascender değerini alır. |
| [get_Descender](./get_descender/)() override | Descender değerini alır. |
| [get_FontBBox](./get_fontbbox/)() override | Alır [FontBBox](../fontbbox/) değerini. |
| [get_FontMatrix](./get_fontmatrix/)() override | FontMatrix değerini alır. |
| [get_IsFixedPitch](./get_isfixedpitch/)() override | Alır IsFixedPitch değerini. |
| [get_LineGap](./get_linegap/)() override | LineGap değerini alır. |
| [get_TypoAscender](./get_typoascender/)() override | TypoAscender değerini alır. |
| [get_TypoDescender](./get_typodescender/)() override | TypoDescender değerini alır. |
| [get_TypoLineGap](./get_typolinegap/)() override | TypoLineGap değerini alır. |
| [get_UnitsPerEM](./get_unitsperem/)() override | UnitsPerEM değerini alır. |
| [GetAscender](./getascender/)(double) override | Döndürür yükselticiyi belirli [Font](../font/) boyutu için. |
| [GetDescender](./getdescender/)(double) override | Döndürür alçaltıcıyı belirli [Font](../font/) boyutu için. |
| [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Döndürür glif BBox. Döndürür [FontBBox](../fontbbox/) eğer BBox glif için tanımlanmamışsa. Belirli font kodlaması miras alanları tarafından geçersiz kılınabilir. |
| [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Döndürür glif genişliğini. Belirli font kodlaması miras alanları tarafından geçersiz kılınabilir. |
| [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Glif çifti için kerning değerini döndürür. |
| [GetTypoAscender](./gettypoascender/)(double) override | Döndürür alçaltıcıyı belirli [Font](../font/) boyutu için. |
| [GetTypoDescender](./gettypodescender/)(double) override | Döndürür alçaltıcıyı belirli [Font](../font/) boyutu için. |
| [GetTypoLineGap](./gettypolinegap/)(double) override | Döndürür satır aralığını belirli [Font](../font/) boyutu için. |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | Dizeyi ölçer ve dize genişliğini döndürür. |
| [set_Ascender](./set_ascender/)(double) override | Ascender değerini alır. |
| [set_Descender](./set_descender/)(double) override | Descender değerini alır. |
| [set_TypoAscender](./set_typoascender/)(double) override | TypoAscender değerini alır. |
| [set_TypoDescender](./set_typodescender/)(double) override | TypoDescender değerini alır. |
| [set_UnitsPerEM](./set_unitsperem/)(uint32_t) override | UnitsPerEM değerini alır. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | Glif genişliğini ayarlar. |
## Ayrıca Bakınız

* Class [IFontMetrics](../ifontmetrics/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
