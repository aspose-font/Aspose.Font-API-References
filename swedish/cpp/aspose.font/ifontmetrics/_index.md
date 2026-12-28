---
title: "Aspose::Font::IFontMetrics klass"
linktitle: "IFontMetrics"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::IFontMetrics klass. Definierar ett gränssnitt för verktyg för teckensnittsmått i C++."
type: docs
weight: 1600
url: /sv/cpp/aspose.font/ifontmetrics/
---
## IFontMetrics class


Definierar ett gränssnitt för verktyg för [Font](../font/) mått.

```cpp
class IFontMetrics : public virtual System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [get_Ascender](./get_ascender/)() | Hämtar ascender-värdet för [Font](../font/) i teckenenheter. |
| virtual [get_Descender](./get_descender/)() | Hämtar descender-värdet för [Font](../font/) i teckenenheter. |
| virtual [get_FontBBox](./get_fontbbox/)() | Hämtar [Font](../font/)-omslutningsruta. |
| virtual [get_FontMatrix](./get_fontmatrix/)() | Hämtar [Font](../font/)-transformationsmatris. |
| virtual [get_IsFixedPitch](./get_isfixedpitch/)() | Sant, om [Font](../font/) är monospaced. |
| virtual [get_LineGap](./get_linegap/)() | Hämtar LineGap-värdet för [Font](../font/) i [Font](../font/)-enheter. |
| virtual [get_TypoAscender](./get_typoascender/)() | Hämtar typografiskt ascender-värde för [Font](../font/) i teckenenheter. |
| virtual [get_TypoDescender](./get_typodescender/)() | Hämtar typografiskt descender-värde för [Font](../font/) i [Font](../font/)-enheter. |
| virtual [get_TypoLineGap](./get_typolinegap/)() | Hämtar typografiskt LineGap-värde för [Font](../font/) i [Font](../font/)-enheter. |
| virtual [get_UnitsPerEM](./get_unitsperem/)() | Hämtar enheter per em. |
| virtual [GetAscender](./getascender/)(double) | Returnerar ascender för specifik [Font](../font/)-storlek. |
| virtual [GetDescender](./getdescender/)(double) | Returnerar descender för specifik [Font](../font/)-storlek. |
| virtual [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Returnerar glyf BBox. |
| virtual [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Returnerar glyfbredd. |
| virtual [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | Returnerar kerningvärde för glyph‑paret. |
| virtual [GetTypoAscender](./gettypoascender/)(double) | Returnerar typografiskt ascender för specifik [Font](../font/)-storlek. |
| virtual [GetTypoDescender](./gettypodescender/)(double) | Returnerar typografiskt descender för specifik [Font](../font/)-storlek. |
| virtual [GetTypoLineGap](./gettypolinegap/)(double) | Returnerar radavstånd för specifik [Font](../font/)-storlek. |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | Mäter sträng och returnerar strängbredd. |
| virtual [set_Ascender](./set_ascender/)(double) | Hämtar ascender-värdet för [Font](../font/) i teckenenheter. |
| virtual [set_Descender](./set_descender/)(double) | Hämtar descender-värdet för [Font](../font/) i teckenenheter. |
| virtual [set_TypoAscender](./set_typoascender/)(double) | Hämtar typografiskt ascender-värde för [Font](../font/) i teckenenheter. |
| virtual [set_TypoDescender](./set_typodescender/)(double) | Hämtar typografiskt descender-värde för [Font](../font/) i [Font](../font/)-enheter. |
| virtual [set_UnitsPerEM](./set_unitsperem/)(uint32_t) | Hämtar enheter per em. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | Ställer in glyph‑bredd. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
