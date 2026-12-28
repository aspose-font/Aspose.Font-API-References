---
title: "Klass Type1Encoding"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Type1.Type1Encoding-klass. Representerar Type1‑fontkodning"
type: docs
weight: 1490
url: /sv/net/aspose.font.type1/type1encoding/
---
## Type1Encoding class

Representerar Type1‑teckensnittskodning.

```csharp
public class Type1Encoding : IFontEncoding, ISupportsNameAddressing
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [DecodeToGid](../../aspose.font.type1/type1encoding/decodetogid/)(uint) | Avkodar Gid till unicode. Glyph‑id är ett unikt nummer för en glyf, vilket är beroende av fonttypen. Till exempel: Type1:s id är ett glyfnamn, en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/))-klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/))-klass. |
| [DecodeToGidParameterized](../../aspose.font.type1/type1encoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametriserad avkodningsmetod. Stöds inte för Type1 Font-typ. |
| [Encode](../../aspose.font.type1/type1encoding/encode/)(uint, uint) | Kodar tecknet. För TTF-teckensnitt är teckenkoden Unicode. Stöds inte för Type1 Font-typer. |
| [GetNameToCharCodeIndex](../../aspose.font.type1/type1encoding/getnametocharcodeindex/)() | Returnerar namn till teckenkodningskarta. Obs: Teckenkod är inte en unicode. Teckenkod är ett teckenindex i teckensnittets kodning "table". |
| [GidToUnicode](../../aspose.font.type1/type1encoding/gidtounicode/)(GlyphId) | Avkodar Gid till Unicode. Glyph‑id är ett unikt nummer för ett tecken, vilket beror på teckensnittstypen. Till exempel: Type1:s id är ett teckennamn, en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/))‑klassen. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/))‑klassen. |
| [UnicodeToGid](../../aspose.font.type1/type1encoding/unicodetogid/)(uint) | Returnerar GlyphId för Unicode. Eller notdef om teckensnittet inte innehåller ett tecken för Unicode. Glyph‑id är ett unikt nummer för ett tecken, vilket beror på teckensnittstypen. Till exempel: Type1:s id är ett teckennamn, en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/))‑klassen. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/))‑klassen. |

### Se även

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


