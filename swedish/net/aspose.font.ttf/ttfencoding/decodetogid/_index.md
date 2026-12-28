---
title: "TtfEncoding.DecodeToGid"
second_title: "Aspose.Font för .NET API-referens"
description: "TtfEncoding-metod. Implementeringen DecodeToGlyphId för TTF-teckensnitt hittar unicode-tabellen och returnerar glyph id för unicode-tecken. Glyph id är ett unikt nummer för en glyph som är beroende av teckensnittstyp. Till exempel är Type1:s id ett glyph-namn, en instans av klassen GlyphStringId. TTF:s id är ett heltalsindex, en instans av klassen GlyphUInt32Id."
type: docs
weight: 10
url: /sv/net/aspose.font.ttf/ttfencoding/decodetogid/
---
## TtfEncoding.DecodeToGid method

TTF Fonts DecodeToGlyphId-implementation hittar unicode-tabellen och returnerar glyph id för unicode-tecken. Glyph id är ett unikt nummer för en glyph, som är beroende av teckensnittstyp. Till exempel: Type1:s id är ett glyph-namn, en instans av ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) class. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) class.

```csharp
public GlyphId DecodeToGid(uint unicode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| unicode | UInt32 | Teckenkod för att få glyph identifier för. |

### Returvärde

Glyph identifier relaterad till angiven teckenkod.

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


