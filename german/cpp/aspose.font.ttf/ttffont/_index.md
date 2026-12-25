---
title: "Aspose::Font::Ttf::TtfFont class"
linktitle: "TtfFont"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Ttf::TtfFont class. Stellt TrueType-Schrift (TTF) in C++ dar."
type: docs
weight: 600
url: /de/cpp/aspose.font.ttf/ttffont/
---
## TtfFont class


Stellt TrueType [Font](../../aspose.font/font/) (TTF) dar.

```cpp
class TtfFont : public Aspose::Font::Font
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Convert](./convert/)(Aspose::Font::FontType) override | Konvertiert die [Font](../../aspose.font/font/) in ein anderes Format. |
| [Convert](./convert/)(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) override | Konvertiert die Schrift in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) | Konvertiert die [Font](../../aspose.font/font/) in ein anderes Format mit begrenztem Zeichensatz. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) | Konvertiert die Schrift in ein anderes Format mit begrenztem Zeichensatz unter Verwendung der angegebenen Konvertierungsoptionen. |
| virtual [get_CffFont](./get_cfffont/)() | Ruft CFF [Font](../../aspose.font/font/) ab, falls vorhanden. |
| [get_Encoding](./get_encoding/)() override | Ruft die [Font](../../aspose.font/font/) Kodierung ab. |
| [get_FontDefinition](./get_fontdefinition/)() override | Ruft die [Font](../../aspose.font/font/) Definition ab. |
| [get_FontFamily](./get_fontfamily/)() override | Liest oder setzt die [Font](../../aspose.font/font/) Familie. |
| [get_FontName](./get_fontname/)() override | Liest oder setzt den [Font](../../aspose.font/font/) Schriftartnamen. |
| [get_FontNames](./get_fontnames/)() override | Ruft die [Font](../../aspose.font/font/) Namen ab. |
| [get_FontStyle](./get_fontstyle/)() override | Ruft den [Font](../../aspose.font/font/) Stil ab. Dies ist ein berechneter Wert, der in einem verallgemeinerten Typ dargestellt wird. |
| [get_FontType](./get_fonttype/)() override | Ruft den [Font](../../aspose.font/font/) Typ ab. Gibt den Wert [FontType.TTF](../../aspose.font/fonttype/) zurück. |
| [get_GlyphIdType](./get_glyphidtype/)() override | Ruft die Glyphen-ID-Typ-Spezifikation ab. |
| [get_IsSymbolic](./get_issymbolic/)() | Gibt true zurück, falls die [Font](../../aspose.font/font/) symbolisch ist. |
| [get_Metrics](./get_metrics/)() override | Ruft die [Font](../../aspose.font/font/) Metriken ab. |
| [get_NumGlyphs](./get_numglyphs/)() override | Ruft die Anzahl der Glyphen in der [Font](../../aspose.font/font/) ab. |
| [get_PostscriptNames](./get_postscriptnames/)() override | Liest Postscript [Font](../../aspose.font/font/) Namen. |
| [get_Style](./get_style/)() override | Liest oder setzt den [Font](../../aspose.font/font/) Stil. Dies ist ein Rohzeichenfolgenwert, der von der [Font](../../aspose.font/font/) Datei bereitgestellt wird. |
| virtual [get_TtfTables](./get_ttftables/)() | Liest TTF-Tabellen. |
| [GetAllGlyphIds](./getallglyphids/)() override | Gibt ein Array aller Glyph‑IDs zurück, die im [Font](../../aspose.font/font/) verfügbar sind. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Font‑Typ abhängt. Die Glyph‑ID eines TTF [Font](../../aspose.font/font/) kann eine Instanz der Klasse ([GlyphStringId](../)) oder der Klasse ([GlyphUInt32Id](../)) sein. Die Adressierung von Glyphen per Name (String) wird für TTF‑Fonts über die Post‑Tabellenzuordnung unterstützt. Im Falle eines CFF [Font](../../aspose.font/font/) werden die CFF‑Strukturen verwendet, um Glyphen per Name zu adressieren. |
| [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Gibt ein Glyph anhand der Glyph‑ID zurück. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Font‑Typ abhängt. Die Glyph‑ID eines TTF [Font](../../aspose.font/font/) kann eine Instanz der Klasse ([GlyphStringId](../)) oder der Klasse ([GlyphUInt32Id](../)) sein. Die Adressierung von Glyphen per Name (String) wird für TTF‑Fonts über die Post‑Tabellenzuordnung unterstützt. Im Falle eines CFF [Font](../../aspose.font/font/) werden die CFF‑Strukturen verwendet, um Glyphen per Name zu adressieren. |
| [GetGlyphById](./getglyphbyid/)(const System::String\&) | Gibt ein Glyph anhand des Glyph‑Namens zurück. Die Adressierung von Glyphen per Name (String) wird für TTF‑Fonts über die Post‑Tabellenzuordnung unterstützt. Im Falle eines CFF [Font](../../aspose.font/font/) werden die CFF‑Strukturen verwendet, um Glyphen per Name zu adressieren. |
| [GetGlyphById](./getglyphbyid/)(const uint32_t\&) | Gibt ein Glyph anhand der Glyph‑ID zurück. |
| virtual [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Liest ein Glyph anhand der übergebenen Glyph‑Kennung und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Font‑Typ abhängt. Die Glyph‑ID eines TTF [Font](../../aspose.font/font/) kann eine Instanz der Klasse ([GlyphStringId](../)) oder der Klasse ([GlyphUInt32Id](../)) sein. Die Adressierung von Glyphen per Name (String) wird für TTF‑Fonts über die Post‑Tabellenzuordnung unterstützt. Im Falle eines CFF [Font](../../aspose.font/font/) werden die CFF‑Strukturen verwendet, um Glyphen per Name zu adressieren. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Liest ein Glyph anhand des übergebenen Glyph‑Namens und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Liest ein Glyph anhand des übergebenen Glyph‑Index und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs. |
| [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) override | Erhalte die Glyph‑Darstellung für Text. |
| [set_FontFamily](./set_fontfamily/)(System::String) override | Liest oder setzt die [Font](../../aspose.font/font/) Familie. |
| [set_FontName](./set_fontname/)(System::String) override | Liest oder setzt den [Font](../../aspose.font/font/) Schriftartnamen. |
| [set_Style](./set_style/)(System::String) override | Liest oder setzt den [Font](../../aspose.font/font/) Stil. Dies ist ein Rohzeichenfolgenwert, der von der [Font](../../aspose.font/font/) Datei bereitgestellt wird. |
## Siehe auch

* Class [Font](../../aspose.font/font/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
