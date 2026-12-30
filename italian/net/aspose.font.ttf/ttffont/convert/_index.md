---
title: "TtfFont.Convert"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "TtfFont metodo. Converte il Font in un altro formato"
type: docs
weight: 160
url: /it/net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

Converte il Font in un altro formato.

```csharp
public override Font Convert(FontType fontType)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | FontType | Tipo di formato del Font in cui convertire. |

### Valore di ritorno

Font convertito in un nuovo formato.

## Osservazioni

Nota: i tipi di font TTF e CFF sono ora supportati solo.

### Vedi anche

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Converte il font in un altro formato utilizzando le opzioni di conversione specificate.

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

Converte il Font in un altro formato con un set di caratteri limitato

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | FontType | Tipo di formato del Font in cui convertire. |
| limitingCharacterSet | ICollection`1 | Una raccolta di codici di carattere che determina quali glifi sono inclusi nel font risultante. Passare null per convertire il font senza limitare il set di glifi. |

### Valore di ritorno

Font convertito in un nuovo formato.

## Osservazioni

Nota: i tipi di font TTF e CFF sono ora supportati solo.

### Vedi anche

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

Converte il font in un altro formato con un set di caratteri limitato utilizzando le opzioni di conversione specificate.

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| fontType | FontType | Tipo di formato del Font in cui convertire. |
| limitingCharacterSet | ICollection`1 | Una raccolta di codici di carattere che determina quali glifi sono inclusi nel font risultante. Passare null per convertire il font senza limitare il set di glifi. |
| options | ConversionOptions | Opzioni che controllano il processo di conversione. |

### Valore di ritorno

Un risultato di conversione contenente il font convertito e informazioni aggiuntive specifiche della conversione, se disponibili

### Vedi anche

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


