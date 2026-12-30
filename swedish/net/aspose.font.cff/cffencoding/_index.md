---
title: "Klass CffEncoding"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Cff.CffEncoding‑klass. Representerar CFF‑Font‑kodning"
type: docs
weight: 20
url: /sv/net/aspose.font.cff/cffencoding/
---
## CffEncoding class

Representerar CFF-typsnittskodning.

```csharp
public class CffEncoding : IFontEncoding, ISupportsNameAddressing
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [DecodeToGid](../../aspose.font.cff/cffencoding/decodetogid/)(uint) | Hämtar Gid för angivet charCode. Denna metod är avsedd för CFF CIDFonts, där charCode måste vara ett giltigt CID‑värde. Glyfid är ett unikt nummer för en glyf, vilket beror på Font‑typ. CFF Font glyfid kan vara en instans av ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) klass eller ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) klass. |
| [DecodeToGidParameterized](../../aspose.font.cff/cffencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametriserad avkodningsmetod. Stöds inte för CFF‑Font‑typ. |
| [Encode](../../aspose.font.cff/cffencoding/encode/)(uint, uint) | Kodar glyfen. Stöds inte för CFF‑Font‑typer. |
| [GetNameToCharCodeIndex](../../aspose.font.cff/cffencoding/getnametocharcodeindex/)() | Returnerar namn till teckenkodningskarta. Obs: teckenkod är inte en unicode. Teckenkod är ett teckenindex i teckensnittets kodning "table". |
| [GetNameToGidIndex](../../aspose.font.cff/cffencoding/getnametogidindex/)() | Returnerar namn till teckenkodningskarta. Obs: Teckenkod är inte en unicode. Teckenkod är ett teckenindex i teckensnittets kodning "table". |
| [GetNameToSidIndex](../../aspose.font.cff/cffencoding/getnametosidindex/)() | Returnerar namn till teckenkodningskarta. Obs: Teckenkod är inte en unicode. Teckenkod är ett teckenindex i teckensnittets kodning "table". |
| [GetSidName](../../aspose.font.cff/cffencoding/getsidname/)(int) | Hämtar namn för den angivna SID:n. |
| [GidToUnicode](../../aspose.font.cff/cffencoding/gidtounicode/)(GlyphId) | Avkodar Gid till unicode. Glyph-id är ett unikt nummer för en glyph, som är typsnittstypberoende. CFF Font glyph-id kan vara en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) klass eller ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) klass. |
| [UnicodeToGid](../../aspose.font.cff/cffencoding/unicodetogid/)(uint) | Avkodar en unicode och returnerar glyph-id. Glyph-id är ett unikt nummer för en glyph, som är typsnittstypberoende. CFF Font glyph-id kan vara en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) klass eller ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) klass. |

### Se även

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


