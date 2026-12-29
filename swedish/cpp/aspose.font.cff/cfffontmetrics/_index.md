---
title: "Aspose::Font::Cff::CffFontMetrics klass"
linktitle: "CffFontMetrics"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Cff::CffFontMetrics klass. Representerar CFF‑teckensnittsmått i C++."
type: docs
weight: 300
url: /sv/cpp/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class


Representerar CFF [Font](../../aspose.font/font/) mått.

```cpp
class CffFontMetrics : public Aspose::Font::FontMetrics
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_Ascender](./get_ascender/)() override | Hämtar Ascender‑värde. |
| [get_Descender](./get_descender/)() override | Hämtar Descender‑värde. |
| [get_FontBBox](./get_fontbbox/)() override | Hämtar [FontBBox](../../aspose.font/fontbbox/) värde. |
| [get_FontMatrix](./get_fontmatrix/)() override | Hämtar FontMatrix‑värde. |
| [get_UnitsPerEM](./get_unitsperem/)() override | Hämtar UnitsPerEM‑värde. |
| [GetFontMatrixForGlyph](./getfontmatrixforglyph/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Beräknar transformationsmatris för glyf angiven av id. |
| [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Returnerar glyfbredd. Kan åsidosättas av specifika [Font](../../aspose.font/font/) kodningsarvingar. |
| [MeasureString](./measurestring/)(const System::String\&, double) override | Mäter sträng och returnerar strängbredd. |
| [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) override | Ställer in glyph‑bredd. |
## Se även

* Class [FontMetrics](../../aspose.font/fontmetrics/)
* Namespace [Aspose::Font::Cff](../)
* Library [Aspose.Font for C++](../../)
