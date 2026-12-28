---
title: "Klass CffFont"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Cff.CffFont-klass. Representerar Compact Font Format CFF"
type: docs
weight: 30
url: /sv/net/aspose.font.cff/cfffont/
---
## CffFont class

Representerar Compact Font Format (CFF).

```csharp
public class CffFont : Font
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [CommonFontsSettings](../../aspose.font.cff/cfffont/commonfontssettings/) { get; set; } | Hämtar/anger inställningar gemensamma för CFF-teckensnitt. Dessa inställningar används i olika scenarier och kan ändras för varje enskilt teckensnitt. |
| override [Encoding](../../aspose.font.cff/cfffont/encoding/) { get; } | Hämtar Font‑kodning. |
| override [FontDefinition](../../aspose.font.cff/cfffont/fontdefinition/) { get; } | Hämtar Font‑definition. |
| override [FontFamily](../../aspose.font.cff/cfffont/fontfamily/) { get; set; } | Hämtar teckensnittsfamilj. Inställaren för teckensnittsfamilj är ännu inte implementerad. |
| override [FontName](../../aspose.font.cff/cfffont/fontname/) { get; set; } | Hämtar eller anger teckensnittets stilnamn. |
| override [FontNames](../../aspose.font.cff/cfffont/fontnames/) { get; } | Hämta teckensnittsnamn. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Hämtar Font‑sparfunktion. |
| override [FontStyle](../../aspose.font.cff/cfffont/fontstyle/) { get; } | Hämtar Font‑stil. Detta är ett värde som beräknas och representeras i en generaliserad typ. |
| override [FontType](../../aspose.font.cff/cfffont/fonttype/) { get; } | Hämtar Font-typ. Returnerar FontType.CFF‑värde. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font‑glyph‑åtkomst. Hämtar glyphs och glyph‑identifierare. |
| override [GlyphIdType](../../aspose.font.cff/cfffont/glyphidtype/) { get; } | Hämtar specifikation för glyph‑id‑typ. |
| [IsCidKeyedFont](../../aspose.font.cff/cfffont/iscidkeyedfont/) { get; } | Hämtar värde som indikerar att Font är cid‑keyed. |
| override [Metrics](../../aspose.font.cff/cfffont/metrics/) { get; } | Hämtar Font‑metrik. |
| override [NumGlyphs](../../aspose.font.cff/cfffont/numglyphs/) { get; } | Hämtar antalet glyphs i Font. |
| override [PostscriptNames](../../aspose.font.cff/cfffont/postscriptnames/) { get; } | Hämtar PostScript Font‑namn. |
| override [Style](../../aspose.font.cff/cfffont/style/) { get; set; } | Hämtar eller anger Font‑stil. Detta är ett rått strängvärde som tillhandahålls av Font‑fil. |
| [TopDictDataProvider](../../aspose.font.cff/cfffont/topdictdataprovider/) { get; } | Hämtar åtkomstmetod för den första top‑nivå DICT i Top DICT INDEX‑struktur. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| override [Convert](../../aspose.font.cff/cfffont/convert/#convert_1)(FontType) | Konverterar Font till ett annat format. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Konverterar font till ett annat format med de angivna konverteringsalternativen. |
| override [GetAllGlyphIds](../../aspose.font.cff/cfffont/getallglyphids/)() | Returnerar en array med alla glyfid‑identifikatorer som finns i Font. Glyfid är ett unikt nummer för en glyf, vilket beror på Font‑typ. CFF Font glyfid kan vara en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) klass eller ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) klass. |
| override [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid)(GlyphId) | Returnerar glyf efter glyfid. Glyfid är ett unikt nummer för en glyf, vilket beror på Font‑typ. CFF Font glyfid kan vara en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) klass eller ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) klass. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_1)(string) | Returnerar glyf efter glyfnamn. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_2)(uint) | Returnerar glyph efter glyph‑id. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Hämtar glyfrepresentation för text. |
| [GetIndexDataProvider](../../aspose.font.cff/cfffont/getindexdataprovider/)(CffIndexProviderType) | Hämtar leverantör för den angivna CFF INDEX‑strukturtypen. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Sparar Font i originalformat. |
| virtual [Save](../../aspose.font/font/save/)(string) | Sparar Font i originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Sparar Font i angivet format. |

### Se även

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


