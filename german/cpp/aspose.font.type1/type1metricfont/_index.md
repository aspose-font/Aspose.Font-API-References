---
title: "Aspose::Font::Type1::Type1MetricFont Klasse"
linktitle: "Type1MetricFont"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Type1::Type1MetricFont Klasse. Type1-Metrik-Schriftimplementierung. Diese Type1-Schrift wird ausschließlich anhand von Metriken erstellt. Funktionen zum Abrufen von Glyphen und einige andere, die eine echte Schrift benötigen, sind nicht erlaubt; nicht erlaubte Funktionen werfen die Ausnahme Type1NotSupportedException. Weitere Eigenschaften (FontName, Weight, Metrics und Encoding) werden aus der Metrikdatei in C++ verwendet."
type: docs
weight: 500
url: /de/cpp/aspose.font.type1/type1metricfont/
---
## Type1MetricFont class


[Type1](../) metric font implementation. This type1 font is created using metrics only. [Glyphs](../../aspose.font.glyphs/) retrieval functions and some other that require real font are not allowed, not allowed functions throw exception [Type1NotSupportedException](../). Other properties (FontName, Weight, Metrics and Encoding) are used from metrics file.

```cpp
class Type1MetricFont : public Aspose::Font::Type1::Type1Font
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_Encoding](./get_encoding/)() override | Kodierung ist in der Metrikdatei definiert. StandardAdobeEncoding: Die Kodierung wird automatisch befüllt. |
| [get_FontFamily](./get_fontfamily/)() override | Liefert die [Font](../../aspose.font/font/) Familie. |
| [get_FontName](./get_fontname/)() override | Liefert den [Font](../../aspose.font/font/) Namen. |
| [get_FontStyle](./get_fontstyle/)() override | Ruft den [Font](../../aspose.font/font/) Stil ab. Dies ist ein berechneter Wert, der in einem verallgemeinerten Typ dargestellt wird. |
| [get_NumGlyphs](./get_numglyphs/)() override | Ruft die Anzahl der Glyphen in der [Font](../../aspose.font/font/) ab. |
| [get_Style](./get_style/)() override | Liefert den [Font](../../aspose.font/font/) Stil. |
| [GetAllGlyphIds](./getallglyphids/)() override | Gibt alle Glyph‑IDs zurück, die im [Font](../../aspose.font/font/) verfügbar sind. Nicht unterstützt für den Typ [Type1MetricFont](./). |
| [GetGlyphById](./getglyphbyid/)(const System::String\&) override | Gibt die Glyphe anhand der Glyph‑ID zurück. Nicht unterstützt für den Typ [Type1MetricFont](./). |
| [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Gibt die Glyphe anhand der Glyph‑ID zurück. Nicht unterstützt für den Typ [Type1MetricFont](./). |
## Siehe auch

* Class [Type1Font](../type1font/)
* Namespace [Aspose::Font::Type1](../)
* Library [Aspose.Font for C++](../../)
