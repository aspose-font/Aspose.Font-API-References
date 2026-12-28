---
title: "Type1Encoding.UnicodeToGid"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo Type1Encoding. Restituisce GlyphId per Unicode. O notdef se il font non contiene il glifo per l'Unicode. Glyph id è un numero unico per un glifo, dipendente dal tipo di font. Per esempio l'id dei Type1 è un nome di glifo, istanza della classe GlyphStringId. L'id dei TTF è un indice intero, istanza della classe GlyphUInt32Id."
type: docs
weight: 60
url: /it/net/aspose.font.type1/type1encoding/unicodetogid/
---
## Type1Encoding.UnicodeToGid method

Restituisce GlyphId per Unicode. O notdef se il font non contiene il glifo per l'Unicode. Glyph id è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'id di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)). L'id di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)).

```csharp
public GlyphId UnicodeToGid(uint unicode)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| unicode | UInt32 | Unicode per ottenere l'identificatore del glifo. |

### Valore di ritorno

Identificatore del glifo relativo all'Unicode fornito.

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Type1Encoding](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


