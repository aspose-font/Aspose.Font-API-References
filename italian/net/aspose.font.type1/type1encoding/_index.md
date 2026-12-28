---
title: "Classe Type1Encoding"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Type1.Type1Encoding. Rappresenta la codifica del Font Type1"
type: docs
weight: 1490
url: /it/net/aspose.font.type1/type1encoding/
---
## Type1Encoding class

Rappresenta la codifica dei Font Type1.

```csharp
public class Type1Encoding : IFontEncoding, ISupportsNameAddressing
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| [DecodeToGid](../../aspose.font.type1/type1encoding/decodetogid/)(uint) | Decodifica Gid in unicode. L'id del glifo è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'id di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). L'id di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.type1/type1encoding/decodetogidparameterized/)(IEncodingParameters, uint) | Metodo di decodifica parametrizzato. Non supportato per il tipo di Font Type1. |
| [Encode](../../aspose.font.type1/type1encoding/encode/)(uint, uint) | Codifica il glifo. Per i font TTF il codice carattere è unicode. Non supportato per i tipi di Font Type1. |
| [GetNameToCharCodeIndex](../../aspose.font.type1/type1encoding/getnametocharcodeindex/)() | Restituisce la mappa di codifica nome a codice carattere. Nota: il codice carattere non è Unicode. Il codice carattere è un indice di carattere nella "tabella" di codifica del font. |
| [GidToUnicode](../../aspose.font.type1/type1encoding/gidtounicode/)(GlyphId) | Decodifica Gid in Unicode. L'id del glifo è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'id di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). L'id di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.type1/type1encoding/unicodetogid/)(uint) | Restituisce GlyphId per unicode. O notdef se il font non contiene un glifo per l'unicode. L'id del glifo è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'id di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). L'id di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |

### Vedi anche

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


