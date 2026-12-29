---
title: "CffEncoding.DecodeToGid"
second_title: "Aspose.Font för .NET API-referens"
description: "CffEncoding‑metod. Hämtar Gid för den angivna charCode. Denna metod är avsedd för CFF CIDFonts där charCode måste vara ett giltigt CID‑värde. Glyph‑id är ett unikt nummer för en glyf som är beroende av fonttyp. CFF‑fontens glyph‑id kan vara en instans av klassen GlyphStringId eller GlyphUInt32Id."
type: docs
weight: 10
url: /sv/net/aspose.font.cff/cffencoding/decodetogid/
---
## CffEncoding.DecodeToGid method

Hämtar Gid för den angivna charCode. Denna metod är avsedd för CFF CIDFonts, där charCode måste vara ett giltigt CID‑värde. Glyph‑id är ett unikt nummer för en glyf, som är beroende av fonttyp. CFF‑fontens glyph‑id kan vara en instans av ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/))‑klassen eller ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/))‑klassen.

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| charCode | UInt32 | Teckenkod (CID) för att få glyph‑identifierare för. |

### Returvärde

Glyph‑identifierare relaterad till den angivna CID.

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [CffEncoding](../)
* namespace [Aspose.Font.Cff](../../../aspose.font.cff/)
* assembly [Aspose.Font](../../../)


