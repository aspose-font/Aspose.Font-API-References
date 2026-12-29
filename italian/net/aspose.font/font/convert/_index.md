---
title: "Font.Convert"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo Font. Converte il Font in un altro formato"
type: docs
weight: 160
url: /it/net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

Converte il Font in un altro formato.

```csharp
public abstract Font Convert(FontType fontType)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | FontType | Tipo di formato del Font in cui convertire. |

### Valore di ritorno

Font convertito in un nuovo formato.

## Osservazioni

Nota: i tipi di font TTF e CFF sono ora supportati solo.

### Vedi anche

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Converte il font in un altro formato utilizzando le opzioni di conversione specificate.

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | FontType | Tipo di formato del Font in cui convertire. |
| options | ConversionOptions | Opzioni che controllano il processo di conversione. |

### Valore di ritorno

Un risultato di conversione contenente il font convertito e informazioni aggiuntive specifiche della conversione, se disponibili.

## Osservazioni

Nota: i tipi di font TTF e CFF sono ora supportati solo.

### Vedi anche

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


