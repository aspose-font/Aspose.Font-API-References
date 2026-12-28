---
title: "Aspose::Font::Font klass"
linktitle: "Font"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Font klass. Representerar basklassen Font i C++."
type: docs
weight: 400
url: /sv/cpp/aspose.font/font/
---
## Font class


Representerar basklassen [Font](./).

```cpp
class Font : public virtual Aspose::Font::IFont,
             public Aspose::Font::Glyphs::IGlyphAccessor,
             public Aspose::Font::IFontSaver,
             public Aspose::Font::Licensing::IVentureLicenseTarget
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [Convert](./convert/)(Aspose::Font::FontType) | Konverterar [Font](./) till ett annat format. |
| virtual [Convert](./convert/)(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) | Konverterar typsnittet till ett annat format med de angivna konverteringsalternativen. |
| virtual [get_Encoding](./get_encoding/)() | Hämtar [Font](./) kodning. |
| virtual [get_FontDefinition](./get_fontdefinition/)() | Hämtar [Font](./) definition. |
| virtual [get_FontFamily](./get_fontfamily/)() | Hämtar eller anger [Font](./) familj. |
| virtual [get_FontName](./get_fontname/)() | Hämtar eller anger [Font](./) typsnittsnamn. |
| virtual [get_FontNames](./get_fontnames/)() | Hämtar [Font](./) namn. |
| [get_FontSaver](./get_fontsaver/)() override | Hämtar [Font](./) sparfunktion. |
| virtual [get_FontStyle](./get_fontstyle/)() | Hämtar [Font](./) stil. Detta är ett värde beräknat och representerat i en generaliserad typ. |
|  | virtual [get_FontType](./get_fonttype/)() | Hämtar [Font](./) typ. |

. |
| [get_GlyphAccessor](./get_glyphaccessor/)() override | [Font](./) glyfåtkomst. Hämtar glyfer och glyfid‑identifierare. |
| virtual [get_GlyphIdType](./get_glyphidtype/)() | Glyfid-typspecifikation. För konsumenter som behöver känna till den faktiska typen 'bytes[]'. |
| virtual [get_Metrics](./get_metrics/)() | Hämtar [Font](./) mått. |
| virtual [get_NumGlyphs](./get_numglyphs/)() | Hämtar antalet glyfer i [Font](./). |
| virtual [get_PostscriptNames](./get_postscriptnames/)() | Hämtar postscript [Font](./) namn. |
| virtual [get_Style](./get_style/)() | Hämtar eller anger [Font](./) stil. Detta är ett rått strängvärde som tillhandahålls av [Font](./)-filen. |
| virtual [GetAllGlyphIds](./getallglyphids/)() | Returnerar alla glyf-id:n, tillgängliga i [Font](./). Glyfid är ett unikt nummer för en glyf, som är beroende av typsnittstyp. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett glyfnamn, en instans av klassen ([GlyphStringId](../)). TTF:s id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)). |
| virtual [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Returnerar en glyf via glyfid. Glyfid är ett unikt nummer för en glyf, som är beroende av typsnittstyp. GlyphId – ett härlett objekt. Till exempel: [Type1](../../aspose.font.type1/)'s id är ett glyfnamn, en instans av klassen ([GlyphStringId](../)). TTF:s id är ett heltalsindex, en instans av klassen ([GlyphUInt32Id](../)). |
| [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) override | Hämtar glyfers representation för text. |
| static [Open](./open/)(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) | Öppnar ett teckensnitt med ett FontDefinition-objekt. |
| static [Open](./open/)(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) | Öppnar ett teckensnitt med teckensnittstyp och strömkälla. |
| static [Open](./open/)(Aspose::Font::FontType, const System::String\&) | Öppnar ett teckensnitt med teckensnittstyp och teckensnittfilnamn. |
| static [Open](./open/)(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) | Öppnar ett teckensnitt med teckensnittstyp och teckensnittsdata som bytearray. |
| [Save](./save/)(const System::SharedPtr\<System::IO::Stream\>\&) override | Sparar [Font](./) i originalformat. |
| [Save](./save/)(const System::String\&) override | Sparar [Font](./) i originalformat. |
| [SaveToFormat](./savetoformat/)(const System::SharedPtr\<System::IO::Stream\>\&, FontSavingFormats) override | Sparar [Font](./) i angivet format. |
| virtual [set_FontFamily](./set_fontfamily/)(System::String) | Hämtar eller anger [Font](./) familj. |
| virtual [set_FontName](./set_fontname/)(System::String) | Hämtar eller anger [Font](./) typsnittsnamn. |
| virtual [set_Style](./set_style/)(System::String) | Hämtar eller anger [Font](./) stil. Detta är ett rått strängvärde som tillhandahålls av [Font](./)-filen. |
## Se även

* Class [IFont](../ifont/)
* Class [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* Class [IFontSaver](../ifontsaver/)
* Class [IVentureLicenseTarget](../../aspose.font.licensing/iventurelicensetarget/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
