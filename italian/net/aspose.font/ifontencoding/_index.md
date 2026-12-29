---
title: "Interfaccia IFontEncoding"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Interfaccia Aspose.Font.IFontEncoding. Definisce un'interfaccia per la codifica dei Font"
type: docs
weight: 530
url: /it/net/aspose.font/ifontencoding/
---
## IFontEncoding interface

Definisce un'interfaccia per la codifica dei Font.

```csharp
public interface IFontEncoding
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| [DecodeToGid](../../aspose.font/ifontencoding/decodetogid/)(uint) | Decodifica un codice carattere e restituisce l'ID glifo. L'ID glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di Type1 è un nome glifo, istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). Nota: il codice carattere non è necessariamente Unicode. Il codice carattere è un indice di carattere nella "tabella" di codifica del Font. |
| [DecodeToGidParameterized](../../aspose.font/ifontencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Metodo di decodifica parametrizzato. Alcuni tipi di font possono avere più algoritmi/mappe di codifica. Pertanto, l'interfaccia [`IEncodingParameters`](../iencodingparameters/) è usata per creare parametri concreti di codifica del font. |
| [Encode](../../aspose.font/ifontencoding/encode/)(uint, uint) | Codifica il glifo. Per i font TTF il charCode è Unicode. |
| [GidToUnicode](../../aspose.font/ifontencoding/gidtounicode/)(GlyphId) | Decodifica Gid in unicode. L'id del glifo è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'id di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). L'id di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font/ifontencoding/unicodetogid/)(uint) | Decodifica un Unicode e restituisce l'ID glifo. L'ID glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di Type1 è un nome glifo, istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |

### Vedi anche

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


