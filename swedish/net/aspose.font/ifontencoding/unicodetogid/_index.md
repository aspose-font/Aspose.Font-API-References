---
title: "IFontEncoding.UnicodeToGid"
second_title: "Aspose.Font för .NET API-referens"
description: "IFontEncoding method. Avkodar en unicode och returnerar glyph-id. Glyph-id är ett unikt nummer för ett glyf som är beroende av typsnittstyp. Till exempel är Type1:s id ett glyfnamn, en instans av klassen GlyphStringId. TTF:s id är ett heltalsindex, en instans av klassen GlyphUInt32Id."
type: docs
weight: 50
url: /sv/net/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding.UnicodeToGid method

Avkodar en unicode och returnerar glyph-id. Glyph-id är ett unikt nummer för ett glyf, som är beroende av typsnittstyp. Till exempel: Type1:s id är ett glyfnamn, en instans av ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/))‑klassen. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/))‑klassen.

```csharp
public GlyphId UnicodeToGid(uint unicode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| unicode | UInt32 | Unicode för att få glyph identifier för. |

### Returvärde

Glyph identifier relaterad till angiven unicode.

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


