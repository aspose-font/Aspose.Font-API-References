---
title: "Aspose::Font::Type1::Type1MetricFont klass"
linktitle: "Type1MetricFont"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Type1::Type1MetricFont klass. Type1-metriskt typsnittimplementation. Detta type1-typsnitt skapas enbart med hjälp av metrik. Funktioner för hämtning av tecken och vissa andra som kräver ett riktigt typsnitt är inte tillåtna; otillåtna funktioner kastar undantaget Type1NotSupportedException. Övriga egenskaper (FontName, Weight, Metrics och Encoding) hämtas från metrikfilen i C++."
type: docs
weight: 500
url: /sv/cpp/aspose.font.type1/type1metricfont/
---
## Type1MetricFont class


[Type1](../) metric font implementation. This type1 font is created using metrics only. [Glyphs](../../aspose.font.glyphs/) retrieval functions and some other that require real font are not allowed, not allowed functions throw exception [Type1NotSupportedException](../). Other properties (FontName, Weight, Metrics and Encoding) are used from metrics file.

```cpp
class Type1MetricFont : public Aspose::Font::Type1::Type1Font
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_Encoding](./get_encoding/)() override | Kodning definieras i metrikfilen. StandardAdobeEncoding: kodningen fylls i automatiskt. |
| [get_FontFamily](./get_fontfamily/)() override | Hämtar [Font](../../aspose.font/font/) familj. |
| [get_FontName](./get_fontname/)() override | Hämtar [Font](../../aspose.font/font/) namn. |
| [get_FontStyle](./get_fontstyle/)() override | Hämtar [Font](../../aspose.font/font/) stil. Detta är ett värde som beräknas och representeras i en generaliserad typ. |
| [get_NumGlyphs](./get_numglyphs/)() override | Hämtar antalet glyfer i [Font](../../aspose.font/font/). |
| [get_Style](./get_style/)() override | Hämtar [Font](../../aspose.font/font/) stil. |
| [GetAllGlyphIds](./getallglyphids/)() override | Returnerar alla tecken‑ID:n som är tillgängliga i [Font](../../aspose.font/font/). Stöds inte för typen [Type1MetricFont](./). |
| [GetGlyphById](./getglyphbyid/)(const System::String\&) override | Returnerar tecken efter tecken‑ID. Stöds inte för typen [Type1MetricFont](./). |
| [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Returnerar tecken efter tecken‑ID. Stöds inte för typen [Type1MetricFont](./). |
## Se även

* Class [Type1Font](../type1font/)
* Namespace [Aspose::Font::Type1](../)
* Library [Aspose.Font for C++](../../)
