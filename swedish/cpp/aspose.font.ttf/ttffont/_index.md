---
title: "Aspose::Font::Ttf::TtfFont klass"
linktitle: "TtfFont"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfFont-klass. Representerar TrueType-typsnitt (TTF) i C++."
type: docs
weight: 600
url: /sv/cpp/aspose.font.ttf/ttffont/
---
## TtfFont class


Representerar TrueType [Font](../../aspose.font/font/) (TTF).

```cpp
class TtfFont : public Aspose::Font::Font
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Convert](./convert/)(Aspose::Font::FontType) override | Konverterar [Font](../../aspose.font/font/) till ett annat format. |
| [Convert](./convert/)(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) override | Konverterar typsnittet till ett annat format med de angivna konverteringsalternativen. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) | Konverterar [Font](../../aspose.font/font/) till ett annat format med begränsad teckenuppsättning. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) | Konverterar typsnittet till ett annat format med begränsad teckenuppsättning med de angivna konverteringsalternativen. |
| virtual [get_CffFont](./get_cfffont/)() | Hämtar CFF [Font](../../aspose.font/font/) om den finns. |
| [get_Encoding](./get_encoding/)() override | Hämtar [Font](../../aspose.font/font/) kodning. |
| [get_FontDefinition](./get_fontdefinition/)() override | Hämtar [Font](../../aspose.font/font/) definition. |
| [get_FontFamily](./get_fontfamily/)() override | Hämtar eller anger [Font](../../aspose.font/font/) familj. |
| [get_FontName](./get_fontname/)() override | Hämtar eller anger [Font](../../aspose.font/font/) stilnamn. |
| [get_FontNames](./get_fontnames/)() override | Hämtar [Font](../../aspose.font/font/) namn. |
| [get_FontStyle](./get_fontstyle/)() override | Hämtar [Font](../../aspose.font/font/) stil. Detta är ett värde som beräknas och representeras i en generaliserad typ. |
| [get_FontType](./get_fonttype/)() override | Hämtar [Font](../../aspose.font/font/) typ. Returnerar värdet [FontType.TTF](../../aspose.font/fonttype/). |
| [get_GlyphIdType](./get_glyphidtype/)() override | Hämtar specifikation för glyph-id-typ. |
| [get_IsSymbolic](./get_issymbolic/)() | Returnerar true om [Font](../../aspose.font/font/) är symbolisk. |
| [get_Metrics](./get_metrics/)() override | Hämtar [Font](../../aspose.font/font/) metriker. |
| [get_NumGlyphs](./get_numglyphs/)() override | Hämtar antalet glyfer i [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() override | Hämtar Postscript [Font](../../aspose.font/font/) namn. |
| [get_Style](./get_style/)() override | Hämtar eller anger [Font](../../aspose.font/font/) stil. Detta är ett rått strängvärde som tillhandahålls av [Font](../../aspose.font/font/) filen. |
| virtual [get_TtfTables](./get_ttftables/)() | Hämtar TTF-tabeller. |
| [GetAllGlyphIds](./getallglyphids/)() override | Returnerar en array med alla glyfid‑identifikatorer som finns i [Font](../../aspose.font/font/). Glyfid är ett unikt nummer för en glyf, som är beroende av typsnittstypen. TTF [Font](../../aspose.font/font/) glyfid kan vara en instans av klassen ([GlyphStringId](../)) eller klassen ([GlyphUInt32Id](../)). Namn (string) glyf‑adressering stöds för TTF‑typsnitt via Post‑tabellmappning. Om en CFF [Font](../../aspose.font/font/) finns inuti, används CFF‑strukturer för att adressera glyfer efter namn. |
| [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Returnerar glyf efter glyfid. Glyfid är ett unikt nummer för en glyf, som är beroende av typsnittstypen. TTF [Font](../../aspose.font/font/) glyfid kan vara en instans av klassen ([GlyphStringId](../)) eller klassen ([GlyphUInt32Id](../)). Namn (string) glyf‑adressering stöds för TTF‑typsnitt via Post‑tabellmappning. Om en CFF [Font](../../aspose.font/font/) finns inuti, används CFF‑strukturer för att adressera glyfer efter namn. |
| [GetGlyphById](./getglyphbyid/)(const System::String\&) | Returnerar glyf efter glyfnamn. Namn (string) glyf‑adressering stöds för TTF‑typsnitt via Post‑tabellmappning. Om en CFF [Font](../../aspose.font/font/) finns inuti, används CFF‑strukturer för att adressera glyfer efter namn. |
| [GetGlyphById](./getglyphbyid/)(const uint32_t\&) | Returnerar glyf efter glyfid. |
| virtual [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Hämtar ett tecken med det angivna teckenidentifieraren och fyller den angivna listan med teckenidentifierare med komponenter av detta tecken. Tecken‑id är ett unikt nummer för ett tecken, som beror på typsnittstyp. TTF [Font](../../aspose.font/font/) tecken‑id kan vara en instans av klassen ([GlyphStringId](../)) eller klassen ([GlyphUInt32Id](../)). Namn (string) teckenadressering stöds för TTF‑typsnitt via Post‑tabellmappning. Om CFF [Font](../../aspose.font/font/) finns inuti, används CFF‑strukturer för att adressera tecken efter namn. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Hämtar ett tecken med det angivna teckennamnet och fyller den angivna listan med teckenidentifierare med komponenter av detta tecken. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Hämtar ett tecken med det angivna teckenindexet och fyller den angivna listan med teckenidentifierare med komponenter av detta tecken. |
| [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) override | Hämta teckenrepresentation för text. |
| [set_FontFamily](./set_fontfamily/)(System::String) override | Hämtar eller anger [Font](../../aspose.font/font/) familj. |
| [set_FontName](./set_fontname/)(System::String) override | Hämtar eller anger [Font](../../aspose.font/font/) stilnamn. |
| [set_Style](./set_style/)(System::String) override | Hämtar eller anger [Font](../../aspose.font/font/) stil. Detta är ett rått strängvärde som tillhandahålls av [Font](../../aspose.font/font/) filen. |
## Se även

* Class [Font](../../aspose.font/font/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
