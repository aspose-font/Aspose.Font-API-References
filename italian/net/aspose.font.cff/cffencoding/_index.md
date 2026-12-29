---
title: "Classe CffEncoding"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Cff.CffEncoding. Rappresenta la codifica del font CFF"
type: docs
weight: 20
url: /it/net/aspose.font.cff/cffencoding/
---
## CffEncoding class

Rappresenta la codifica del font CFF.

```csharp
public class CffEncoding : IFontEncoding, ISupportsNameAddressing
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| [DecodeToGid](../../aspose.font.cff/cffencoding/decodetogid/)(uint) | Ottiene il Gid per il charCode fornito. Questo metodo è progettato per i CFF CIDFonts, dove charCode deve essere un valore CID valido. L'ID del glifo è un numero unico per un glifo, dipendente dal tipo di font. L'ID del glifo CFF può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.cff/cffencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Metodo di decodifica parametrizzato. Non supportato per il tipo di font CFF. |
| [Encode](../../aspose.font.cff/cffencoding/encode/)(uint, uint) | Codifica il glifo. Non supportato per i tipi di font CFF. |
| [GetNameToCharCodeIndex](../../aspose.font.cff/cffencoding/getnametocharcodeindex/)() | Restituisce la mappa di codifica nome a codice carattere. Nota: il codice carattere non è Unicode. Il codice carattere è un indice di carattere nella "tabella" di codifica del font. |
| [GetNameToGidIndex](../../aspose.font.cff/cffencoding/getnametogidindex/)() | Restituisce la mappa di codifica nome a codice carattere. Nota: il codice carattere non è Unicode. Il codice carattere è un indice di carattere nella "tabella" di codifica del font. |
| [GetNameToSidIndex](../../aspose.font.cff/cffencoding/getnametosidindex/)() | Restituisce la mappa di codifica nome a codice carattere. Nota: il codice carattere non è Unicode. Il codice carattere è un indice di carattere nella "tabella" di codifica del font. |
| [GetSidName](../../aspose.font.cff/cffencoding/getsidname/)(int) | Ottiene il nome per il SID specificato. |
| [GidToUnicode](../../aspose.font.cff/cffencoding/gidtounicode/)(GlyphId) | Decodifica il Gid in Unicode. L'ID del glifo è un numero unico per un glifo, dipendente dal tipo di font. L'ID del glifo CFF può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.cff/cffencoding/unicodetogid/)(uint) | Decodifica un Unicode e restituisce l'ID del glifo. L'ID del glifo è un numero unico per un glifo, dipendente dal tipo di font. L'ID del glifo CFF può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |

### Vedi anche

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


