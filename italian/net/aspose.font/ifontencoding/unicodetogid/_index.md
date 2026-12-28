---
title: "IFontEncoding.UnicodeToGid"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo IFontEncoding. Decodifica un unicode e restituisce l'id del glifo. L'id del glifo è un numero unico per un glifo che dipende dal tipo di carattere. Per esempio l'id dei Type1 è un nome di glifo, istanza della classe GlyphStringId. L'id dei TTF è un indice intero, istanza della classe GlyphUInt32Id."
type: docs
weight: 50
url: /it/net/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding.UnicodeToGid method

Decodifica un unicode e restituisce l'id del glifo. L'id del glifo è un numero unico per un glifo, che dipende dal tipo di carattere. Per esempio: l'id del Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)). L'id del TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)).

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
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


