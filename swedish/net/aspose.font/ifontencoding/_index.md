---
title: "Interface IFontEncoding"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.IFontEncoding interface. Definierar ett gränssnitt för teckensnittskodning"
type: docs
weight: 530
url: /sv/net/aspose.font/ifontencoding/
---
## IFontEncoding interface

Definierar ett gränssnitt för teckensnittskodning.

```csharp
public interface IFontEncoding
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [DecodeToGid](../../aspose.font/ifontencoding/decodetogid/)(uint) | Avkodar en teckenkod och returnerar glyph-id. Glyph-id är ett unikt nummer för en glyph, som är beroende av teckensnittstyp. Till exempel: Type1:s id är ett glyph-namn, en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font/glyphuint32id/)) klass. Obs: teckenkod är inte nödvändigtvis Unicode. Teckenkod är ett teckenindex i teckensnittskodningens "tabell". |
| [DecodeToGidParameterized](../../aspose.font/ifontencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametriserad avkodningsmetod. Vissa teckensnittstyper kan ha flera kodningsalgoritmer/kartor. Så används [`IEncodingParameters`](../iencodingparameters/) interface för att skapa konkreta teckensnittskodningsparametrar. |
| [Encode](../../aspose.font/ifontencoding/encode/)(uint, uint) | Kodar glyphen. För TTF-teckensnitt är charCode Unicode. |
| [GidToUnicode](../../aspose.font/ifontencoding/gidtounicode/)(GlyphId) | Avkodar Gid till unicode. Glyph‑id är ett unikt nummer för en glyf, vilket är beroende av fonttypen. Till exempel: Type1:s id är ett glyfnamn, en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/))-klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/))-klass. |
| [UnicodeToGid](../../aspose.font/ifontencoding/unicodetogid/)(uint) | Avkodar en Unicode och returnerar glyph-id. Glyph-id är ett unikt nummer för en glyph, som är beroende av teckensnittstyp. Till exempel: Type1:s id är ett glyph-namn, en instans av ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) klass. |

### Se även

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


