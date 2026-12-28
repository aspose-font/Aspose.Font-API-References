---
title: "Aspose::Font::FontMetrics class"
linktitle: "FontMetrics"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::FontMetrics class. Representerar teckensnittsmått i C++."
type: docs
weight: 800
url: /sv/cpp/aspose.font/fontmetrics/
---
## FontMetrics class


Representerar [Font](../font/) mått.

```cpp
class FontMetrics : public Aspose::Font::IFontMetrics
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_Ascender](./get_ascender/)() override | Hämtar Ascender‑värde. |
| [get_Descender](./get_descender/)() override | Hämtar Descender‑värde. |
| [get_FontBBox](./get_fontbbox/)() override | Hämtar värdet för [FontBBox](../fontbbox/). |
| [get_FontMatrix](./get_fontmatrix/)() override | Hämtar FontMatrix‑värde. |
| [get_IsFixedPitch](./get_isfixedpitch/)() override | Hämtar värdet för IsFixedPitch. |
| [get_LineGap](./get_linegap/)() override | Hämtar LineGap‑värde. |
| [get_TypoAscender](./get_typoascender/)() override | Hämtar TypoAscender‑värde. |
| [get_TypoDescender](./get_typodescender/)() override | Hämtar TypoDescender‑värde. |
| [get_TypoLineGap](./get_typolinegap/)() override | Hämtar TypoLineGap‑värde. |
| [get_UnitsPerEM](./get_unitsperem/)() override | Hämtar UnitsPerEM‑värde. |
| [GetAscender](./getascender/)(double) override | Returnerar ascender för specifik [Font](../font/)-storlek. |
| [GetDescender](./getdescender/)(double) override | Returnerar descender för specifik [Font](../font/)-storlek. |
| [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Returnerar teckenets BBox. Returnerar [FontBBox](../fontbbox/) om BBox inte var definierad för tecknet. Kan åsidosättas av specifika teckenkodningsarvtagare. |
| [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Returnerar teckenbredd. Kan åsidosättas av specifika teckenkodningsarvtagare. |
| [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Returnerar kerningvärde för glyph‑paret. |
| [GetTypoAscender](./gettypoascender/)(double) override | Returnerar descender för specifik [Font](../font/)-storlek. |
| [GetTypoDescender](./gettypodescender/)(double) override | Returnerar descender för specifik [Font](../font/)-storlek. |
| [GetTypoLineGap](./gettypolinegap/)(double) override | Returnerar radavstånd för specifik [Font](../font/)-storlek. |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | Mäter sträng och returnerar strängbredd. |
| [set_Ascender](./set_ascender/)(double) override | Hämtar Ascender‑värde. |
| [set_Descender](./set_descender/)(double) override | Hämtar Descender‑värde. |
| [set_TypoAscender](./set_typoascender/)(double) override | Hämtar TypoAscender‑värde. |
| [set_TypoDescender](./set_typodescender/)(double) override | Hämtar TypoDescender‑värde. |
| [set_UnitsPerEM](./set_unitsperem/)(uint32_t) override | Hämtar UnitsPerEM‑värde. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | Ställer in glyph‑bredd. |
## Se även

* Class [IFontMetrics](../ifontmetrics/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
