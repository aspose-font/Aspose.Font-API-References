---
title: "IFontEncoding.DecodeToGid"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo IFontEncoding. Decodifica un codice carattere e restituisce l'id del glifo. L'id del glifo è un numero unico per un glifo che dipende dal tipo di carattere. Per esempio l'id dei Type1 è un nome di glifo, istanza della classe GlyphStringId. L'id dei TTF è un indice intero, istanza della classe GlyphUInt32Id. Nota: il codice carattere non è necessariamente un unicode. Il codice carattere è un indice di carattere nella tabella di codifica del Font."
type: docs
weight: 10
url: /it/net/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding.DecodeToGid method

Decodifica un codice carattere e restituisce l'id del glifo. L'id del glifo è un numero unico per un glifo, che dipende dal tipo di carattere. Per esempio: l'id del Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)). L'id del TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)). Nota: il codice carattere non è necessariamente un unicode. Il codice carattere è un indice di carattere nella \"tabella\" di codifica del Font.

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| charCode | UInt32 | Codice carattere per ottenere l'identificatore del glifo. |

### Valore di ritorno

Identificatore del glifo relativo al charCode fornito.

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


