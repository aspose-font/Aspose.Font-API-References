---
title: "TtfEncoding.DecodeToGid"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo TtfEncoding. L'implementazione DecodeToGlyphId per i font TTF trova la tabella Unicode e restituisce l'ID glifo per il carattere Unicode. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di carattere. Per esempio, l'ID di Type1 è un nome glifo, istanza della classe GlyphStringId. L'ID di TTF è un indice intero, istanza della classe GlyphUInt32Id."
type: docs
weight: 10
url: /it/net/aspose.font.ttf/ttfencoding/decodetogid/
---
## TtfEncoding.DecodeToGid method

L'implementazione DecodeToGlyphId del font TTF trova la tabella Unicode e restituisce l'ID glifo per il carattere Unicode. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di carattere. Per esempio: l'ID di Type1 è un nome glifo, istanza della classe ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) . L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) .

```csharp
public GlyphId DecodeToGid(uint unicode)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| unicode | UInt32 | Codice carattere per ottenere l'identificatore del glifo. |

### Valore di ritorno

Identificatore del glifo relativo al codice carattere fornito.

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


