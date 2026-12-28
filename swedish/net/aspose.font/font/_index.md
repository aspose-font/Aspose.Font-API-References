---
title: "Klass Font"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Font‑klass. Representerar bas‑Font‑klass."
type: docs
weight: 310
url: /sv/net/aspose.font/font/
---
## Font class

Representerar basklassen Font.

```csharp
public abstract class Font : IFont, IFontSaver, IGlyphAccessor
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| abstract [Encoding](../../aspose.font/font/encoding/) { get; } | Hämtar Font‑kodning. |
| abstract [FontDefinition](../../aspose.font/font/fontdefinition/) { get; } | Hämtar Font‑definition. |
| abstract [FontFamily](../../aspose.font/font/fontfamily/) { get; set; } | Hämtar eller anger Font‑familj. |
| abstract [FontName](../../aspose.font/font/fontname/) { get; set; } | Hämtar eller anger Font‑ansiktsnamn. |
| abstract [FontNames](../../aspose.font/font/fontnames/) { get; } | Hämtar Font‑namn. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Hämtar Font‑sparfunktion. |
| abstract [FontStyle](../../aspose.font/font/fontstyle/) { get; } | Hämtar Font‑stil. Detta är ett värde som beräknas och representeras i en generaliserad typ. |
| abstract [FontType](../../aspose.font/font/fonttype/) { get; } | Hämtar Font‑typ. Type1, TrueType etc. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font‑glyph‑åtkomst. Hämtar glyphs och glyph‑identifierare. |
| abstract [GlyphIdType](../../aspose.font/font/glyphidtype/) { get; } | Specifikation av glyph‑id‑typ. För konsumenter som behöver känna till den faktiska typen 'bytes[]'. |
| abstract [Metrics](../../aspose.font/font/metrics/) { get; } | Hämtar Font‑metrik. |
| abstract [NumGlyphs](../../aspose.font/font/numglyphs/) { get; } | Hämtar antalet glyphs i Font. |
| abstract [PostscriptNames](../../aspose.font/font/postscriptnames/) { get; } | Hämtar PostScript Font‑namn. |
| abstract [Style](../../aspose.font/font/style/) { get; set; } | Hämtar eller anger Font‑stil. Detta är ett rått strängvärde som tillhandahålls av Font‑filen. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Open](../../aspose.font/font/open/#open_3)(FontDefinition) | Öppnar ett teckensnitt med hjälp av FontDefinition-objektet. |
| static [Open](../../aspose.font/font/open/#open_1)(FontType, byte[]) | Öppnar ett teckensnitt med hjälp av teckensnittstyp och teckensnittsdatas bytearray. |
| static [Open](../../aspose.font/font/open/#open)(FontType, StreamSource) | Öppnar ett teckensnitt med hjälp av teckensnittstyp och strömkälla. |
| static [Open](../../aspose.font/font/open/#open_2)(FontType, string) | Öppnar ett teckensnitt med hjälp av teckensnittstyp och teckensnittets filnamn. |
| abstract [Convert](../../aspose.font/font/convert/#convert_1)(FontType) | Konverterar Font till ett annat format. |
| virtual [Convert](../../aspose.font/font/convert/#convert)(FontType, ConversionOptions) | Konverterar font till ett annat format med de angivna konverteringsalternativen. |
| abstract [GetAllGlyphIds](../../aspose.font/font/getallglyphids/)() | Returnerar alla glyph‑id:n, som finns i Fonten. Glyph‑id är ett unikt nummer för en glyph, vilket är beroende av font‑typen. Till exempel: Type1:s id är ett glyph‑namn, en instans av ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/))‑klassen. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/))‑klassen. |
| abstract [GetGlyphById](../../aspose.font/font/getglyphbyid/)(GlyphId) | Returnerar tecken efter tecken‑id. Tecken‑id är ett unikt nummer för ett tecken, som är beroende av teckensnittstyp. GlyphId – härlett objekt. Till exempel: Type1:s id är ett teckennamn, en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/))‑klassen. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/))‑klassen. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Hämtar glyfrepresentation för text. |
| virtual [Save](../../aspose.font/font/save/#save)(Stream) | Sparar Font i originalformat. |
| virtual [Save](../../aspose.font/font/save/#save_1)(string) | Sparar Font i originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Sparar Font i angivet format. |

### Se även

* interface [IFont](../ifont/)
* interface [IFontSaver](../ifontsaver/)
* interface [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


