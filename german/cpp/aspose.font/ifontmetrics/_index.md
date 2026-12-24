---
title: "Aspose::Font::IFontMetrics Klasse"
linktitle: "IFontMetrics"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::IFontMetrics Klasse. Definiert eine Schnittstelle für Font-Metrik-Tools in C++."
type: docs
weight: 1600
url: /de/cpp/aspose.font/ifontmetrics/
---
## IFontMetrics class


Definiert eine Schnittstelle für [Font](../font/) Metrik-Tools.

```cpp
class IFontMetrics : public virtual System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [get_Ascender](./get_ascender/)() | Liefert den Aufstiegswert des [Font](../font/) in Font-Einheiten. |
| virtual [get_Descender](./get_descender/)() | Liefert den Abstiegwert des [Font](../font/) in Font-Einheiten. |
| virtual [get_FontBBox](./get_fontbbox/)() | Liefert die Begrenzungsbox des [Font](../font/). |
| virtual [get_FontMatrix](./get_fontmatrix/)() | Liefert die Transformationsmatrix des [Font](../font/). |
| virtual [get_IsFixedPitch](./get_isfixedpitch/)() | Wahr, wenn der [Font](../font/) eine feste Breite hat. |
| virtual [get_LineGap](./get_linegap/)() | Liefert den LineGap-Wert des [Font](../font/) in [Font](../font/)-Einheiten. |
| virtual [get_TypoAscender](./get_typoascender/)() | Liefert den typografischen Aufstiegswert des [Font](../font/) in Font-Einheiten. |
| virtual [get_TypoDescender](./get_typodescender/)() | Liefert den typografischen Abstiegwert des [Font](../font/) in [Font](../font/)-Einheiten. |
| virtual [get_TypoLineGap](./get_typolinegap/)() | Liefert den typografischen LineGap-Wert des [Font](../font/) in [Font](../font/)-Einheiten. |
| virtual [get_UnitsPerEM](./get_unitsperem/)() | Liefert Einheiten pro Em. |
| virtual [GetAscender](./getascender/)(double) | Gibt den Aufstiegswert für eine bestimmte [Font](../font/)-Größe zurück. |
| virtual [GetDescender](./getdescender/)(double) | Gibt den Abstiegwert für eine bestimmte [Font](../font/)-Größe zurück. |
| virtual [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Gibt die Glyphen-BBox zurück. |
| virtual [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Gibt die Glyphenbreite zurück. |
| virtual [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | Gibt den Kerning-Wert für das Glyph-Paar zurück. |
| virtual [GetTypoAscender](./gettypoascender/)(double) | Gibt den typografischen Aufwärtshöhenwert für eine bestimmte [Font](../font/) Größe zurück. |
| virtual [GetTypoDescender](./gettypodescender/)(double) | Gibt den typografischen Abwärtshöhenwert für eine bestimmte [Font](../font/) Größe zurück. |
| virtual [GetTypoLineGap](./gettypolinegap/)(double) | Gibt den Zeilenabstand für eine bestimmte [Font](../font/) Größe zurück. |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | Misst die Zeichenkette und gibt die Breite der Zeichenkette zurück. |
| virtual [set_Ascender](./set_ascender/)(double) | Liefert den Aufstiegswert des [Font](../font/) in Font-Einheiten. |
| virtual [set_Descender](./set_descender/)(double) | Liefert den Abstiegwert des [Font](../font/) in Font-Einheiten. |
| virtual [set_TypoAscender](./set_typoascender/)(double) | Liefert den typografischen Aufstiegswert des [Font](../font/) in Font-Einheiten. |
| virtual [set_TypoDescender](./set_typodescender/)(double) | Liefert den typografischen Abstiegwert des [Font](../font/) in [Font](../font/)-Einheiten. |
| virtual [set_UnitsPerEM](./set_unitsperem/)(uint32_t) | Liefert Einheiten pro Em. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | Setzt die Glyph-Breite. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
