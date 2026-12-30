---
title: "IFontEncoding.GidToUnicode"
second_title: "Aspose.Font för .NET API-referens"
description: "IFontEncoding method. Avkodar Gid till unicode. Glyph-id är ett unikt nummer för ett glyf som är beroende av typsnittstyp. Till exempel är Type1:s id ett glyfnamn, en instans av klassen GlyphStringId. TTF:s id är ett heltalsindex, en instans av klassen GlyphUInt32Id."
type: docs
weight: 40
url: /sv/net/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding.GidToUnicode method

Avkodar Gid till unicode. Glyfid är ett unikt nummer för ett glyf, vilket är beroende av teckensnittstyp. Till exempel: Type1:s id är ett glyfnamn, en instans av ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) klass.

```csharp
public uint GidToUnicode(GlyphId gid)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| gid | GlyphId | Glyph‑identifierare för symbolen som ska avkodas. |

### Returvärde

Unicode‑värde relaterat till det angivna glyph‑id‑et.

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


