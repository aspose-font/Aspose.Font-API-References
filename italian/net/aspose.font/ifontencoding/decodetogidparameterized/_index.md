---
title: "IFontEncoding.DecodeToGidParameterized"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo IFontEncoding. Metodo di decodifica parametrizzata. Alcuni tipi di carattere possono avere più algoritmi/mappe di codifica. Pertanto l'interfaccia IEncodingParameters è usata per creare parametri concreti di codifica del carattere."
type: docs
weight: 20
url: /it/net/aspose.font/ifontencoding/decodetogidparameterized/
---
## IFontEncoding.DecodeToGidParameterized method

Metodo di decodifica parametrizzata. Alcuni tipi di carattere possono avere più algoritmi/mappe di codifica. Quindi, l'interfaccia [`IEncodingParameters`](../../iencodingparameters/) è usata per creare parametri concreti di codifica del carattere.

```csharp
public GlyphId DecodeToGidParameterized(IEncodingParameters parameters, uint charCode)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| parameters | IEncodingParameters | Implementazione dell'interfaccia [`IEncodingParameters`](../../iencodingparameters/). |
| charCode | UInt32 | Codice carattere per ottenere l'identificatore del glifo. |

### Valore di ritorno

Identificatore del glifo relativo al codice carattere fornito.

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IEncodingParameters](../../iencodingparameters/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


