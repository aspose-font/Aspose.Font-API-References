---
title: "TtfFont.Convert"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método TtfFont. Convierte la Font a otro formato"
type: docs
weight: 160
url: /es/net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

Convierte la Font a otro formato.

```csharp
public override Font Convert(FontType fontType)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | FontType | Tipo de formato de Font al que convertir. |

### Valor devuelto

Font convertido a nuevo formato.

## Observaciones

Nota: los tipos de fuente TTF y CFF ahora solo son compatibles.

### Ver también

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Convierte la font a otro formato usando las opciones de conversión especificadas.

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

Convierte la Font a otro formato con un conjunto de caracteres limitado

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | FontType | Tipo de formato de Font al que convertir. |
| limitingCharacterSet | ICollection`1 | Una colección de códigos de caracteres que determina qué glifos se incluyen en la fuente resultante. Pase null para convertir la fuente sin restringir el conjunto de glifos. |

### Valor devuelto

Font convertido a nuevo formato.

## Observaciones

Nota: los tipos de fuente TTF y CFF ahora solo son compatibles.

### Ver también

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

Convierte la font a otro formato con un conjunto de caracteres limitado usando las opciones de conversión especificadas.

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fontType | FontType | Tipo de formato de Font al que convertir. |
| limitingCharacterSet | ICollection`1 | Una colección de códigos de caracteres que determina qué glifos se incluyen en la fuente resultante. Pase null para convertir la fuente sin restringir el conjunto de glifos. |
| options | ConversionOptions | Opciones que controlan el proceso de conversión. |

### Valor devuelto

Un resultado de conversión que contiene la fuente convertida y información adicional específica de la conversión, si está disponible

### Ver también

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


