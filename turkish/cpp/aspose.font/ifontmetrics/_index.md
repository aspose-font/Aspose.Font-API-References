---
title: "Aspose::Font::IFontMetrics sınıfı"
linktitle: "IFontMetrics"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::IFontMetrics sınıfı. C++'ta Font ölçüm araçları için bir arayüz tanımlar."
type: docs
weight: 1600
url: /tr/cpp/aspose.font/ifontmetrics/
---
## IFontMetrics class


[Font](../font/) ölçüm araçları için bir arayüz tanımlar.

```cpp
class IFontMetrics : public virtual System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [get_Ascender](./get_ascender/)() | [Font](../font/) font birimlerinde yükseltici değerini alır. |
| virtual [get_Descender](./get_descender/)() | [Font](../font/) font birimlerinde alçaltıcı değerini alır. |
| virtual [get_FontBBox](./get_fontbbox/)() | Alır [Font](../font/) sınırlama kutusunu. |
| virtual [get_FontMatrix](./get_fontmatrix/)() | Alır [Font](../font/) dönüşüm matrisini. |
| virtual [get_IsFixedPitch](./get_isfixedpitch/)() | Doğru, eğer [Font](../font/) tek aralıklıysa. |
| virtual [get_LineGap](./get_linegap/)() | Alır [Font](../font/) LineGap değerini [Font](../font/) birimlerinde. |
| virtual [get_TypoAscender](./get_typoascender/)() | Alır [Font](../font/) tipografik yükseltici değerini font birimlerinde. |
| virtual [get_TypoDescender](./get_typodescender/)() | Alır [Font](../font/) tipografik alçaltıcı değerini [Font](../font/) birimlerinde. |
| virtual [get_TypoLineGap](./get_typolinegap/)() | Alır [Font](../font/) tipografik LineGap değerini [Font](../font/) birimlerinde. |
| virtual [get_UnitsPerEM](./get_unitsperem/)() | Alır em başına birimleri. |
| virtual [GetAscender](./getascender/)(double) | Döndürür yükselticiyi belirli [Font](../font/) boyutu için. |
| virtual [GetDescender](./getdescender/)(double) | Döndürür alçaltıcıyı belirli [Font](../font/) boyutu için. |
| virtual [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Döndürür glif BBox. |
| virtual [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Döndürür glif genişliğini. |
| virtual [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | Glif çifti için kerning değerini döndürür. |
| virtual [GetTypoAscender](./gettypoascender/)(double) | Döndürür tipografik yükselticiyi belirli [Font](../font/) boyutu için. |
| virtual [GetTypoDescender](./gettypodescender/)(double) | Döndürür tipografik alçaltıcıyı belirli [Font](../font/) boyutu için. |
| virtual [GetTypoLineGap](./gettypolinegap/)(double) | Döndürür satır aralığını belirli [Font](../font/) boyutu için. |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | Dizeyi ölçer ve dize genişliğini döndürür. |
| virtual [set_Ascender](./set_ascender/)(double) | [Font](../font/) font birimlerinde yükseltici değerini alır. |
| virtual [set_Descender](./set_descender/)(double) | [Font](../font/) font birimlerinde alçaltıcı değerini alır. |
| virtual [set_TypoAscender](./set_typoascender/)(double) | Alır [Font](../font/) tipografik yükseltici değerini font birimlerinde. |
| virtual [set_TypoDescender](./set_typodescender/)(double) | Alır [Font](../font/) tipografik alçaltıcı değerini [Font](../font/) birimlerinde. |
| virtual [set_UnitsPerEM](./set_unitsperem/)(uint32_t) | Alır em başına birimleri. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | Glif genişliğini ayarlar. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
