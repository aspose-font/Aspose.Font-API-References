---
title: "Klass TtfEncoding"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Ttf.TtfEncoding-klass. Representerar TTF Font-kodning"
type: docs
weight: 890
url: /sv/net/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class

Representerar TTF-typsnitts kodning.

```csharp
public class TtfEncoding : IFontEncoding
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [DecodeToGid](../../aspose.font.ttf/ttfencoding/decodetogid/)(uint) | TTF Fonts DecodeToGlyphId-implementation hittar unicode-tabellen och returnerar glyph-id för ett unicode-tecken. Glyph-id är ett unikt nummer för en glyph, vilket är beroende av teckensnittstyp. Till exempel: Type1:s id är ett glyph-namn, en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) klass. |
| [DecodeToGidParameterized](../../aspose.font.ttf/ttfencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametriserad version tillåter att använda en specifik CMap-tabell (inte unicode). |
| [Encode](../../aspose.font.ttf/ttfencoding/encode/)(uint, uint) | Kodar glyphen. För TTF-teckensnitt är teckenkoden unicode. |
| [GidToUnicode](../../aspose.font.ttf/ttfencoding/gidtounicode/)(GlyphId) | Dekodar glyph-id till unicode. Glyph-id är ett unikt nummer för en glyph, vilket är beroende av teckensnittstyp. Till exempel: Type1:s id är ett glyph-namn, en instans av ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) klass. |
| [UnicodeToGid](../../aspose.font.ttf/ttfencoding/unicodetogid/)(uint) | Dekodar en unicode och returnerar glyph-id. |

### Se även

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


