---
title: "Classe GlyphId"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Glyphs.GlyphId. Rappresenta gli ID glifo disponibili nel Font. L'ID glifo è un numero univoco per un glifo che dipende dal tipo di font. Per esempio l'ID dei Type1 è un nome di glifo, istanza della classe GlyphStringId. L'ID dei TTF è un indice intero, istanza della classe GlyphUInt32Id."
type: docs
weight: 440
url: /it/net/aspose.font.glyphs/glyphid/
---
## GlyphId class

Rappresenta gli ID glifo, disponibili nel Font. L'ID glifo è un numero univoco per un glifo, che dipende dal tipo di font. Per esempio: l'ID di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../glyphuint32id/)).

```csharp
public abstract class GlyphId
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Equals](../../aspose.font.glyphs/glyphid/equals/)(object) | Restituisce true se due ID glifo non sono uguali. |
| abstract [GetHashCode](../../aspose.font.glyphs/glyphid/gethashcode/)() | Restituisce l'hashcode dell'oggetto. |
| virtual [ToGlyphStringId](../../aspose.font.glyphs/glyphid/toglyphstringid/)() | Conversione virtuale a GlyphUInt32Id. GlyphUInt32Id sovrascrive per restituire l'istanza. |
| virtual [ToGlyphUInt32Id](../../aspose.font.glyphs/glyphid/toglyphuint32id/)() | Conversione virtuale a GlyphUInt32Id. GlyphUInt32Id sovrascrive per restituire l'istanza. |
| abstract [ToString](../../aspose.font.glyphs/glyphid/tostring/)() | Restituisce la rappresentazione stringa dell'ID glifo. |
| [operator ==](../../aspose.font.glyphs/glyphid/op_equality/) | Restituisce true se due ID glifo sono uguali. |
| [operator !=](../../aspose.font.glyphs/glyphid/op_inequality/) | Restituisce true se due ID glifo non sono uguali. |

### Vedi anche

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


