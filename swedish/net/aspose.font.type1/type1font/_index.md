---
title: "Klass Type1Font"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Type1.Type1Font‑klass. Representerar Type1 Font"
type: docs
weight: 1500
url: /sv/net/aspose.font.type1/type1font/
---
## Type1Font class

Representerar Type1-typsnitt.

```csharp
public class Type1Font : Font
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1font/encoding/) { get; } | Hämtar Font‑kodning. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Hämtar Font‑definition. |
| override [FontFamily](../../aspose.font.type1/type1font/fontfamily/) { get; set; } | Hämtar teckensnittsfamilj. Inställaren för teckensnittsfamilj är ännu inte implementerad. |
| override [FontName](../../aspose.font.type1/type1font/fontname/) { get; set; } | Hämtar teckensnittets ansiktsnamn. Sättaren för teckensnittets ansiktsnamn är ännu inte implementerad. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Hämtar Font‑namn. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Hämtar Font‑sparfunktion. |
| override [FontStyle](../../aspose.font.type1/type1font/fontstyle/) { get; } | Hämtar Font‑stil. Detta är ett värde som beräknas och representeras i en generaliserad typ. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Hämtar teckensnittstyp. Returnerar värdet FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font‑glyph‑åtkomst. Hämtar glyphs och glyph‑identifierare. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Specifikation av glyfid-typ. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Hämtar Font‑metrik. |
| override [NumGlyphs](../../aspose.font.type1/type1font/numglyphs/) { get; } | Hämtar antalet glyphs i Font. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Hämtar PostScript Font‑namn. |
| override [Style](../../aspose.font.type1/type1font/style/) { get; set; } | Hämtar teckensnittsstil. Detta är ett rått strängvärde som tillhandahålls av teckensnittsfilen. Sättaren för Style är ännu inte implementerad. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/#convert_1)(FontType) | Konverterar Font till ett annat format. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Konverterar font till ett annat format med de angivna konverteringsalternativen. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1font/getallglyphids/)() | Returnerar en array med alla glyph‑id:n som finns i teckensnittet. Glyph‑id är ett unikt nummer för ett tecken, vilket beror på teckensnittstypen. Type1 Font‑glyph‑id kan vara en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/))‑klassen eller ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/))‑klassen. |
| override [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid)(GlyphId) | Returnerar tecken efter glyph‑id. Glyph‑id är ett unikt nummer för ett tecken, vilket beror på teckensnittstypen. Type1 Font‑glyph‑id kan vara en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/))‑klassen eller ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/))‑klassen. |
| virtual [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_1)(string) | Returnerar glyph efter glyph‑id. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_2)(uint) | Returnerar glyph efter glyph‑id. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Hämtar glyfrepresentation för text. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Sparar Font i originalformat. |
| virtual [Save](../../aspose.font/font/save/)(string) | Sparar Font i originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Sparar Font i angivet format. |

### Se även

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


