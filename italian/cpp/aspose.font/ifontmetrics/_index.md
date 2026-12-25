---
title: "Aspose::Font::IFontMetrics classe"
linktitle: "IFontMetrics"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::IFontMetrics classe. Definisce un'interfaccia per gli strumenti di metriche del Font in C++."
type: docs
weight: 1600
url: /it/cpp/aspose.font/ifontmetrics/
---
## IFontMetrics class


Definisce un'interfaccia per gli strumenti di metriche del [Font](../font/).

```cpp
class IFontMetrics : public virtual System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [get_Ascender](./get_ascender/)() | Restituisce il valore ascendente del [Font](../font/) in unità del font. |
| virtual [get_Descender](./get_descender/)() | Restituisce il valore discendente del [Font](../font/) in unità del font. |
| virtual [get_FontBBox](./get_fontbbox/)() | Restituisce il riquadro di delimitazione del [Font](../font/). |
| virtual [get_FontMatrix](./get_fontmatrix/)() | Restituisce la matrice di trasformazione del [Font](../font/). |
| virtual [get_IsFixedPitch](./get_isfixedpitch/)() | Vero, se il [Font](../font/) è a larghezza fissa. |
| virtual [get_LineGap](./get_linegap/)() | Restituisce il valore LineGap del [Font](../font/) in unità del [Font](../font/). |
| virtual [get_TypoAscender](./get_typoascender/)() | Restituisce il valore ascendente tipografico del [Font](../font/) in unità del font. |
| virtual [get_TypoDescender](./get_typodescender/)() | Restituisce il valore discendente tipografico del [Font](../font/) in unità del [Font](../font/). |
| virtual [get_TypoLineGap](./get_typolinegap/)() | Restituisce il valore tipografico LineGap del [Font](../font/) in unità del [Font](../font/). |
| virtual [get_UnitsPerEM](./get_unitsperem/)() | Restituisce le unità per em. |
| virtual [GetAscender](./getascender/)(double) | Restituisce l'ascendente per una dimensione specifica del [Font](../font/). |
| virtual [GetDescender](./getdescender/)(double) | Restituisce il discendente per una dimensione specifica del [Font](../font/). |
| virtual [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Restituisce il BBox del glifo. |
| virtual [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Restituisce la larghezza del glifo. |
| virtual [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | Restituisce il valore di kerning per la coppia di glifi. |
| virtual [GetTypoAscender](./gettypoascender/)(double) | Restituisce l'ascendente tipografico per una dimensione specifica del [Font](../font/). |
| virtual [GetTypoDescender](./gettypodescender/)(double) | Restituisce il discendente tipografico per una dimensione specifica del [Font](../font/). |
| virtual [GetTypoLineGap](./gettypolinegap/)(double) | Restituisce il gap di linea per una dimensione specifica del [Font](../font/). |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | Misura la stringa e restituisce la larghezza della stringa. |
| virtual [set_Ascender](./set_ascender/)(double) | Restituisce il valore ascendente del [Font](../font/) in unità del font. |
| virtual [set_Descender](./set_descender/)(double) | Restituisce il valore discendente del [Font](../font/) in unità del font. |
| virtual [set_TypoAscender](./set_typoascender/)(double) | Restituisce il valore ascendente tipografico del [Font](../font/) in unità del font. |
| virtual [set_TypoDescender](./set_typodescender/)(double) | Restituisce il valore discendente tipografico del [Font](../font/) in unità del [Font](../font/). |
| virtual [set_UnitsPerEM](./set_unitsperem/)(uint32_t) | Restituisce le unità per em. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | Imposta la larghezza del glifo. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
