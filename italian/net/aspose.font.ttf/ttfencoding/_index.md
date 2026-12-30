---
title: "Classe TtfEncoding"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Ttf.TtfEncoding. Rappresenta la codifica del font TTF"
type: docs
weight: 890
url: /it/net/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class

Rappresenta la codifica del font TTF.

```csharp
public class TtfEncoding : IFontEncoding
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| [DecodeToGid](../../aspose.font.ttf/ttfencoding/decodetogid/)(uint) | L'implementazione DecodeToGlyphId del font TTF trova la tabella Unicode e restituisce l'ID glifo per il carattere Unicode. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'ID di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.ttf/ttfencoding/decodetogidparameterized/)(IEncodingParameters, uint) | La versione parametrizzata consente di utilizzare una tabella CMap specifica (non Unicode). |
| [Encode](../../aspose.font.ttf/ttfencoding/encode/)(uint, uint) | Codifica il glifo. Per i font TTF il codice del carattere è Unicode. |
| [GidToUnicode](../../aspose.font.ttf/ttfencoding/gidtounicode/)(GlyphId) | Decodifica l'ID glifo in Unicode. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'ID di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.ttf/ttfencoding/unicodetogid/)(uint) | Decodifica un carattere Unicode e restituisce l'ID glifo. |

### Vedi anche

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


