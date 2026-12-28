---
title: "Type1Encoding.UnicodeToGid"
second_title: "Aspose.Font för .NET API-referens"
description: "Type1Encoding metod. Returnerar GlyphId för unicode. Eller notdef om teckensnittet inte innehåller ett glyf för unicode. Glyfid är ett unikt nummer för ett glyf som är beroende av teckensnittstyp. Till exempel är Type1:s id ett glyfnamn, en instans av klassen GlyphStringId. TTF:s id är ett heltalsindex, en instans av klassen GlyphUInt32Id."
type: docs
weight: 60
url: /sv/net/aspose.font.type1/type1encoding/unicodetogid/
---
## Type1Encoding.UnicodeToGid method

Returnerar GlyphId för unicode. Eller notdef om teckensnittet inte innehåller ett glyf för unicode. Glyfid är ett unikt nummer för ett glyf, vilket är beroende av teckensnittstyp. Till exempel: Type1:s id är ett glyfnamn, en instans av ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) klass. TTF:s id är ett heltalsindex, en instans av ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) klass.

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
* class [Type1Encoding](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


