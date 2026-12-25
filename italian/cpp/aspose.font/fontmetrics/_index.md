---
title: "classe Aspose::Font::FontMetrics"
linktitle: "FontMetrics"
second_title: "Aspose.Font per C++"
description: "classe Aspose::Font::FontMetrics. Rappresenta le metriche del font in C++."
type: docs
weight: 800
url: /it/cpp/aspose.font/fontmetrics/
---
## FontMetrics class


Rappresenta le metriche del [Font](../font/).

```cpp
class FontMetrics : public Aspose::Font::IFontMetrics
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_Ascender](./get_ascender/)() override | Ottiene il valore Ascender. |
| [get_Descender](./get_descender/)() override | Ottiene il valore Descender. |
| [get_FontBBox](./get_fontbbox/)() override | Ottiene il valore di [FontBBox](../fontbbox/). |
| [get_FontMatrix](./get_fontmatrix/)() override | Ottiene il valore FontMatrix. |
| [get_IsFixedPitch](./get_isfixedpitch/)() override | Ottiene il valore di IsFixedPitch. |
| [get_LineGap](./get_linegap/)() override | Ottiene il valore di LineGap. |
| [get_TypoAscender](./get_typoascender/)() override | Ottiene il valore TypoAscender. |
| [get_TypoDescender](./get_typodescender/)() override | Ottiene il valore TypoDescender. |
| [get_TypoLineGap](./get_typolinegap/)() override | Ottiene il valore TypoLineGap. |
| [get_UnitsPerEM](./get_unitsperem/)() override | Ottiene il valore UnitsPerEM. |
| [GetAscender](./getascender/)(double) override | Restituisce l'ascendente per una dimensione specifica del [Font](../font/). |
| [GetDescender](./getdescender/)(double) override | Restituisce il discendente per una dimensione specifica del [Font](../font/). |
| [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Restituisce il BBox del glifo. Restituisce [FontBBox](../fontbbox/) se il BBox non è stato definito per il glifo. Può essere sovrascritto da eredi di codifiche di font specifiche. |
| [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Restituisce la larghezza del glifo. Può essere sovrascritto da eredi di codifiche di font specifiche. |
| [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Restituisce il valore di kerning per la coppia di glifi. |
| [GetTypoAscender](./gettypoascender/)(double) override | Restituisce il discendente per una dimensione specifica del [Font](../font/). |
| [GetTypoDescender](./gettypodescender/)(double) override | Restituisce il discendente per una dimensione specifica del [Font](../font/). |
| [GetTypoLineGap](./gettypolinegap/)(double) override | Restituisce il gap di linea per una dimensione specifica del [Font](../font/). |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | Misura la stringa e restituisce la larghezza della stringa. |
| [set_Ascender](./set_ascender/)(double) override | Ottiene il valore Ascender. |
| [set_Descender](./set_descender/)(double) override | Ottiene il valore Descender. |
| [set_TypoAscender](./set_typoascender/)(double) override | Ottiene il valore TypoAscender. |
| [set_TypoDescender](./set_typodescender/)(double) override | Ottiene il valore TypoDescender. |
| [set_UnitsPerEM](./set_unitsperem/)(uint32_t) override | Ottiene il valore UnitsPerEM. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | Imposta la larghezza del glifo. |
## Vedi anche

* Class [IFontMetrics](../ifontmetrics/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
