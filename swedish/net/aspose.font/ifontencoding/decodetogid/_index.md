---
title: "IFontEncoding.DecodeToGid"
second_title: "Aspose.Font för .NET API-referens"
description: "IFontEncoding method. Avkodar en teckenkod och returnerar glyph-id. Glyph-id är ett unikt nummer för ett glyf som är beroende av typsnittstyp. Till exempel är Type1:s id ett glyfnamn, en instans av klassen GlyphStringId. TTF:s id är ett heltalsindex, en instans av klassen GlyphUInt32Id. Observera att teckenkod inte nödvändigtvis är en unicode. Teckenkod är ett teckenindex i typsnittets kodningstabell."
type: docs
weight: 10
url: /sv/net/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding.DecodeToGid method

Avkodar en teckenkod och returnerar glyph-id. Glyph-id är ett unikt nummer för ett glyf, som är beroende av typsnittstyp. Till exempel: Type1:s id är ett glyfnamn, en instans av ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/))‑klassen. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/))‑klassen. Obs: teckenkod är inte nödvändigtvis en unicode. Teckenkod är ett teckenindex i typsnittets kodning "tabell".

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| charCode | UInt32 | Teckenkod för att få glyph identifier för. |

### Returvärde

Glyph‑identifierare relaterad till den angivna charCode.

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


