---
title: "CffEncoding.DecodeToGid"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo CffEncoding. Ottiene il Gid per il charCode fornito. Questo metodo è progettato per i CFF CIDFonts dove il charCode deve essere un valore CID valido. L'ID del glifo è un numero unico per un glifo che dipende dal tipo di font. L'ID del glifo del Font CFF può essere un'istanza della classe GlyphStringId o della classe GlyphUInt32Id."
type: docs
weight: 10
url: /it/net/aspose.font.cff/cffencoding/decodetogid/
---
## CffEncoding.DecodeToGid method

Ottiene il Gid per il charCode fornito. Questo metodo è progettato per i CFF CIDFonts, dove il charCode deve essere un valore CID valido. L'ID del glifo è un numero unico per un glifo, che dipende dal tipo di font. L'ID del glifo del Font CFF può essere un'istanza della classe ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)).

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| charCode | UInt32 | Codice carattere (CID) per cui ottenere l'identificatore del glifo. |

### Valore di ritorno

Identificatore del glifo relativo al CID passato.

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [CffEncoding](../)
* namespace [Aspose.Font.Cff](../../../aspose.font.cff/)
* assembly [Aspose.Font](../../../)


