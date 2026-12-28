---
title: "Klassen TtfFont"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Ttf.TtfFont-klass. Representerar TrueType Font TTF"
type: docs
weight: 910
url: /sv/net/aspose.font.ttf/ttffont/
---
## TtfFont class

Representerar TrueType-typsnitt (TTF).

```csharp
public class TtfFont : Font
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [CffFont](../../aspose.font.ttf/ttffont/cfffont/) { get; } | Hämtar CFF Font om den finns. |
| override [Encoding](../../aspose.font.ttf/ttffont/encoding/) { get; } | Hämtar Font‑kodning. |
| override [FontDefinition](../../aspose.font.ttf/ttffont/fontdefinition/) { get; } | Hämtar Font‑definition. |
| override [FontFamily](../../aspose.font.ttf/ttffont/fontfamily/) { get; set; } | Hämtar eller anger Font‑familj. |
| override [FontName](../../aspose.font.ttf/ttffont/fontname/) { get; set; } | Hämtar eller anger Font‑ansiktsnamn. |
| override [FontNames](../../aspose.font.ttf/ttffont/fontnames/) { get; } | Hämtar Font‑namn. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Hämtar Font‑sparfunktion. |
| override [FontStyle](../../aspose.font.ttf/ttffont/fontstyle/) { get; } | Hämtar Font‑stil. Detta är ett värde som beräknas och representeras i en generaliserad typ. |
| override [FontType](../../aspose.font.ttf/ttffont/fonttype/) { get; } | Hämtar Font‑typ. Returnerar värdet FontType.TTF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font‑glyph‑åtkomst. Hämtar glyphs och glyph‑identifierare. |
| override [GlyphIdType](../../aspose.font.ttf/ttffont/glyphidtype/) { get; } | Hämtar specifikation för glyph‑id‑typ. |
| [IsSymbolic](../../aspose.font.ttf/ttffont/issymbolic/) { get; } | Returnerar true om Font är symbolisk. |
| override [Metrics](../../aspose.font.ttf/ttffont/metrics/) { get; } | Hämtar Font‑metrik. |
| override [NumGlyphs](../../aspose.font.ttf/ttffont/numglyphs/) { get; } | Hämtar antalet glyphs i Font. |
| override [PostscriptNames](../../aspose.font.ttf/ttffont/postscriptnames/) { get; } | Hämtar Postscript Font‑namn. |
| override [Style](../../aspose.font.ttf/ttffont/style/) { get; set; } | Hämtar eller anger Font‑stil. Detta är ett rått strängvärde som tillhandahålls av Font‑filen. |
| virtual [TtfTables](../../aspose.font.ttf/ttffont/ttftables/) { get; } | Hämtar TTF‑tabeller. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert_2)(FontType) | Konverterar Font till ett annat format. |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert)(FontType, ConversionOptions) | Konverterar font till ett annat format med de angivna konverteringsalternativen. |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_3)(FontType, ICollection&lt;uint&gt;) | Konverterar Font till ett annat format med begränsad teckenuppsättning. |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_1)(FontType, ICollection&lt;uint&gt;, ConversionOptions) | Konverterar font till ett annat format med begränsad teckenuppsättning med de angivna konverteringsalternativen. |
| override [GetAllGlyphIds](../../aspose.font.ttf/ttffont/getallglyphids/)() | Returnerar en array med alla glyph‑id:n som finns i Font. Glyph‑id är ett unikt nummer för en glyph, som är beroende av fonttyp. TTF Font glyph‑id kan vara en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/))‑klass eller ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/))‑klass. Namn (sträng) glyph‑adressering stöds för TTF‑fonter via Post‑tabellmappning. Om en CFF‑font finns inuti används CFF‑strukturerna för att adressera glyphs efter namn. |
| override [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid)(GlyphId) | Returnerar glyph efter glyph‑id. Glyph‑id är ett unikt nummer för en glyph, som är beroende av fonttyp. TTF Font glyph‑id kan vara en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/))‑klass eller ([`GlyphUInt32Id`](../../aspose.font/glyphuint32id/))‑klass. Namn (sträng) glyph‑adressering stöds för TTF‑fonter via Post‑tabellmappning. Om en CFF‑font finns inuti används CFF‑strukturerna för att adressera glyphs efter namn. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_1)(string) | Returnerar glyph efter glyph‑namn. Namn (sträng) glyph‑adressering stöds för TTF‑fonter via Post‑tabellmappning. Om en CFF‑font finns inuti används CFF‑strukturerna för att adressera glyphs efter namn. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_2)(uint) | Returnerar glyph efter glyph‑id. |
| virtual [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid)(GlyphId, GlyphIdList) | Hämtar en glyph med det angivna glyph‑identifieraren och fyller den medföljande listan med glyph‑identifierare med komponenterna i denna glyph. Glyph‑id är ett unikt nummer för en glyph, som är beroende av fonttyp. TTF Font glyph‑id kan vara en instans av ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/))‑klass eller ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/))‑klass. Namn (sträng) glyph‑adressering stöds för TTF‑fonter via Post‑tabellmappning. Om en CFF‑font finns inuti används CFF‑strukturerna för att adressera glyphs efter namn. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_1)(string, GlyphIdList) | Hämtar en glyph med det angivna glyph‑namnet och fyller den medföljande listan med glyph‑identifierare med komponenterna i denna glyph. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_2)(uint, GlyphIdList) | Hämtar en glyph med det angivna glyph‑indexet och fyller den medföljande listan med glyph‑identifierare med komponenterna i denna glyph. |
| override [GetGlyphsForText](../../aspose.font.ttf/ttffont/getglyphsfortext/)(string) | Hämta glyph‑representation för text. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Sparar Font i originalformat. |
| virtual [Save](../../aspose.font/font/save/)(string) | Sparar Font i originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Sparar Font i angivet format. |

### Se även

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


