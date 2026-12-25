---
title: "Classe Aspose::Font::Cff::CffFontMetrics"
linktitle: "CffFontMetrics"
second_title: "Aspose.Font per C++"
description: "Classe Aspose::Font::Cff::CffFontMetrics. Rappresenta le metriche del Font CFF in C++."
type: docs
weight: 300
url: /it/cpp/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class


Rappresenta le metriche del [Font](../../aspose.font/font/) CFF.

```cpp
class CffFontMetrics : public Aspose::Font::FontMetrics
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_Ascender](./get_ascender/)() override | Ottiene il valore Ascender. |
| [get_Descender](./get_descender/)() override | Ottiene il valore Descender. |
| [get_FontBBox](./get_fontbbox/)() override | Ottiene il valore di [FontBBox](../../aspose.font/fontbbox/). |
| [get_FontMatrix](./get_fontmatrix/)() override | Ottiene il valore FontMatrix. |
| [get_UnitsPerEM](./get_unitsperem/)() override | Ottiene il valore UnitsPerEM. |
| [GetFontMatrixForGlyph](./getfontmatrixforglyph/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Calcola la matrice di trasformazione per il glifo specificato per ID. |
| [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Restituisce la larghezza del glifo. Può essere sovrascritta da eredi di codifica specifici del [Font](../../aspose.font/font/). |
| [MeasureString](./measurestring/)(const System::String\&, double) override | Misura la stringa e restituisce la larghezza della stringa. |
| [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) override | Imposta la larghezza del glifo. |
## Vedi anche

* Class [FontMetrics](../../aspose.font/fontmetrics/)
* Namespace [Aspose::Font::Cff](../)
* Library [Aspose.Font for C++](../../)
