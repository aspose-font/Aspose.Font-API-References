---
title: "TtfEncoding.GidToUnicode"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo TtfEncoding. Decodifica l'ID del glifo in Unicode. L'ID del glifo è un numero unico per un glifo dipendente dal tipo di font. Per esempio l'ID dei Type1 è un'istanza di nome glifo della classe GlyphStringId. L'ID dei TTF è un'istanza di indice intero della classe GlyphUInt32Id."
type: docs
weight: 40
url: /it/net/aspose.font.ttf/ttfencoding/gidtounicode/
---
## TtfEncoding.GidToUnicode method

Decodifica l'ID glifo in Unicode. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di carattere. Per esempio: l'ID di Type1 è un nome glifo, istanza della classe ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) . L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) .

```csharp
public uint GidToUnicode(GlyphId glyphId)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| glyphId | GlyphId | Identificatore del glifo del simbolo da decodificare. |

### Valore di ritorno

Valore Unicode relativo all'ID glifo fornito.

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


