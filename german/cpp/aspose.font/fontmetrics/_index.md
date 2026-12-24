---
title: "Aspose::Font::FontMetrics Klasse"
linktitle: "FontMetrics"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::FontMetrics Klasse. Stellt Schriftmetriken in C++ dar."
type: docs
weight: 800
url: /de/cpp/aspose.font/fontmetrics/
---
## FontMetrics class


Stellt [Font](../font/) Metriken dar.

```cpp
class FontMetrics : public Aspose::Font::IFontMetrics
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_Ascender](./get_ascender/)() override | Liefert Ascender-Wert. |
| [get_Descender](./get_descender/)() override | Liefert Descender-Wert. |
| [get_FontBBox](./get_fontbbox/)() override | Liefert den Wert von [FontBBox](../fontbbox/) zurück. |
| [get_FontMatrix](./get_fontmatrix/)() override | Liefert FontMatrix-Wert. |
| [get_IsFixedPitch](./get_isfixedpitch/)() override | Liefert den IsFixedPitch‑Wert zurück. |
| [get_LineGap](./get_linegap/)() override | Liefert den LineGap-Wert. |
| [get_TypoAscender](./get_typoascender/)() override | Liefert den TypoAscender-Wert. |
| [get_TypoDescender](./get_typodescender/)() override | Liefert den TypoDescender-Wert. |
| [get_TypoLineGap](./get_typolinegap/)() override | Liefert den TypoLineGap-Wert. |
| [get_UnitsPerEM](./get_unitsperem/)() override | Liefert den UnitsPerEM-Wert. |
| [GetAscender](./getascender/)(double) override | Gibt den Aufstiegswert für eine bestimmte [Font](../font/)-Größe zurück. |
| [GetDescender](./getdescender/)(double) override | Gibt den Abstiegwert für eine bestimmte [Font](../font/)-Größe zurück. |
| [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Gibt das Glyph-BBox zurück. Gibt [FontBBox](../fontbbox/) zurück, wenn das BBox für das Glyph nicht definiert war. Kann von spezifischen Font-Encoding-Erben überschrieben werden. |
| [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Gibt die Glyph-Breite zurück. Kann von spezifischen Font-Encoding-Erben überschrieben werden. |
| [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Gibt den Kerning-Wert für das Glyph-Paar zurück. |
| [GetTypoAscender](./gettypoascender/)(double) override | Gibt den Abstiegwert für eine bestimmte [Font](../font/)-Größe zurück. |
| [GetTypoDescender](./gettypodescender/)(double) override | Gibt den Abstiegwert für eine bestimmte [Font](../font/)-Größe zurück. |
| [GetTypoLineGap](./gettypolinegap/)(double) override | Gibt den Zeilenabstand für eine bestimmte [Font](../font/) Größe zurück. |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | Misst die Zeichenkette und gibt die Breite der Zeichenkette zurück. |
| [set_Ascender](./set_ascender/)(double) override | Liefert Ascender-Wert. |
| [set_Descender](./set_descender/)(double) override | Liefert Descender-Wert. |
| [set_TypoAscender](./set_typoascender/)(double) override | Liefert den TypoAscender-Wert. |
| [set_TypoDescender](./set_typodescender/)(double) override | Liefert den TypoDescender-Wert. |
| [set_UnitsPerEM](./set_unitsperem/)(uint32_t) override | Liefert den UnitsPerEM-Wert. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | Setzt die Glyph-Breite. |
## Siehe auch

* Class [IFontMetrics](../ifontmetrics/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
