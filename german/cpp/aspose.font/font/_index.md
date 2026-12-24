---
title: "Aspose::Font::Font Klasse"
linktitle: "Schriftart"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Font Klasse. Stellt die Basisklasse Font in C++ dar."
type: docs
weight: 400
url: /de/cpp/aspose.font/font/
---
## Font class


Stellt die Basis-[Font](./)-Klasse dar.

```cpp
class Font : public virtual Aspose::Font::IFont,
             public Aspose::Font::Glyphs::IGlyphAccessor,
             public Aspose::Font::IFontSaver,
             public Aspose::Font::Licensing::IVentureLicenseTarget
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [Convert](./convert/)(Aspose::Font::FontType) | Konvertiert den [Font](./) in ein anderes Format. |
| virtual [Convert](./convert/)(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) | Konvertiert die Schrift in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen. |
| virtual [get_Encoding](./get_encoding/)() | Ermittelt die [Font](./)-Kodierung. |
| virtual [get_FontDefinition](./get_fontdefinition/)() | Ermittelt die [Font](./)-Definition. |
| virtual [get_FontFamily](./get_fontfamily/)() | Ermittelt oder setzt die [Font](./)-Familie. |
| virtual [get_FontName](./get_fontname/)() | Ermittelt oder setzt den [Font](./)-Schriftnamen. |
| virtual [get_FontNames](./get_fontnames/)() | Ermittelt die [Font](./)-Namen. |
| [get_FontSaver](./get_fontsaver/)() override | Ermittelt die [Font](./)-Speicherfunktion. |
| virtual [get_FontStyle](./get_fontstyle/)() | Ermittelt den [Font](./)-Stil. Dies ist ein Wert, der berechnet und in einem verallgemeinerten Typ dargestellt wird. |
|  | virtual [get_FontType](./get_fonttype/)() | Ermittelt den [Font](./)-Typ. |

. |
| [get_GlyphAccessor](./get_glyphaccessor/)() override | [Font](./) Glyph-Zugriff. Ruft Glyphs und Glyph-Identifikatoren ab. |
| virtual [get_GlyphIdType](./get_glyphidtype/)() | Glyph-ID-Typenspezifikation. Für Verbraucher, die den tatsächlichen Typ von 'bytes[]' kennen müssen. |
| virtual [get_Metrics](./get_metrics/)() | Ermittelt [Font](./)-Metriken. |
| virtual [get_NumGlyphs](./get_numglyphs/)() | Ermittelt die Anzahl der Glyphen im [Font](./). |
| virtual [get_PostscriptNames](./get_postscriptnames/)() | Ermittelt die PostScript-[Font](./)-Namen. |
| virtual [get_Style](./get_style/)() | Liest oder setzt den Stil des [Font](./). Dies ist ein Rohzeichenfolgenwert, der von der [Font](./)-Datei bereitgestellt wird. |
| virtual [GetAllGlyphIds](./getallglyphids/)() | Gibt alle Glyph‑IDs zurück, die im [Font](./) verfügbar sind. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Font‑Typ abhängt. Zum Beispiel: Die ID von [Type1](../../aspose.font.type1/) ist ein Glyph‑Name, eine Instanz der Klasse ([GlyphStringId](../)). Die ID von TTF ist ein int‑Index, eine Instanz der Klasse ([GlyphUInt32Id](../)). |
| virtual [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Gibt ein Glyph anhand seiner Glyph‑ID zurück. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Font‑Typ abhängt. GlyphId – abgeleitetes Objekt. Zum Beispiel: Die ID von [Type1](../../aspose.font.type1/) ist ein Glyph‑Name, eine Instanz der Klasse ([GlyphStringId](../)). Die ID von TTF ist ein int‑Index, eine Instanz der Klasse ([GlyphUInt32Id](../)). |
| [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) override | Ermittelt die Glyphen‑Darstellung für Text. |
| static [Open](./open/)(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) | Öffnet eine Schriftart mithilfe eines FontDefinition‑Objekts. |
| static [Open](./open/)(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) | Öffnet eine Schriftart mithilfe des Schriftarttyps und einer Datenstromquelle. |
| static [Open](./open/)(Aspose::Font::FontType, const System::String\&) | Öffnet eine Schriftart mithilfe des Schriftarttyps und des Schriftartdateinamens. |
| static [Open](./open/)(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) | Öffnet eine Schriftart mithilfe des Schriftarttyps und eines Byte‑Arrays mit Schriftartdaten. |
| [Save](./save/)(const System::SharedPtr\<System::IO::Stream\>\&) override | Speichert das [Font](./) im Originalformat. |
| [Save](./save/)(const System::String\&) override | Speichert das [Font](./) im Originalformat. |
| [SaveToFormat](./savetoformat/)(const System::SharedPtr\<System::IO::Stream\>\&, FontSavingFormats) override | Speichert das [Font](./) im angegebenen Format. |
| virtual [set_FontFamily](./set_fontfamily/)(System::String) | Ermittelt oder setzt die [Font](./)-Familie. |
| virtual [set_FontName](./set_fontname/)(System::String) | Ermittelt oder setzt den [Font](./)-Schriftnamen. |
| virtual [set_Style](./set_style/)(System::String) | Liest oder setzt den Stil des [Font](./). Dies ist ein Rohzeichenfolgenwert, der von der [Font](./)-Datei bereitgestellt wird. |
## Siehe auch

* Class [IFont](../ifont/)
* Class [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* Class [IFontSaver](../ifontsaver/)
* Class [IVentureLicenseTarget](../../aspose.font.licensing/iventurelicensetarget/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
