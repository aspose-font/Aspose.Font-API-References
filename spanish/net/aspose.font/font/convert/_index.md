---
title: "Font.Convert"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método Font. Convierte la Font en otro formato"
type: docs
weight: 160
url: /es/net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

Convierte la Font a otro formato.

```csharp
public abstract Font Convert(FontType fontType)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | FontType | Tipo de formato de Font al que convertir. |

### Valor devuelto

Font convertido a nuevo formato.

## Observaciones

Nota: los tipos de fuente TTF y CFF ahora solo son compatibles.

### Ver también

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Convierte la font a otro formato usando las opciones de conversión especificadas.

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | FontType | Tipo de formato de Font al que convertir. |
| options | ConversionOptions | Opciones que controlan el proceso de conversión. |

### Valor devuelto

Un resultado de conversión que contiene la fuente convertida y información adicional específica de la conversión, si está disponible.

## Observaciones

Nota: los tipos de fuente TTF y CFF ahora solo son compatibles.

### Ver también

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


