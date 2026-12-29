---
title: "IFontEncoding.GidToUnicode"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo IFontEncoding. Decodifica Gid in Unicode. L'id del glifo è un numero unico per un glifo dipendente dal tipo di carattere. Per esempio l'id dei Type1 è un'istanza di nome glifo della classe GlyphStringId. L'id dei TTF è un indice intero istanza della classe GlyphUInt32Id."
type: docs
weight: 40
url: /it/net/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding.GidToUnicode method

Decodifica Gid in Unicode. Glyph id è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'id di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)). L'id di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)).

```csharp
public uint GidToUnicode(GlyphId gid)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| gid | GlyphId | Identificatore del glifo del simbolo da decodificare. |

### Valore di ritorno

Valore Unicode relativo all'ID glifo fornito.

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


