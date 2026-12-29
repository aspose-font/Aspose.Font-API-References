---
title: "IFontMorseEncoder.Encode"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método IFontMorseEncoder. Codifica texto en código Morse y devuelve el resultado como conjunto de glifos (identificadores de glifos)"
type: docs
weight: 10
url: /es/net/aspose.font.textutils/ifontmorseencoder/encode/
---
## Encode(string, IFont, MorseAlphabets, char, char) {#encode}

Codifica texto en código Morse y devuelve el resultado como conjunto de glifos (identificadores de glifo).

```csharp
public GlyphId[] Encode(string text, IFont font, MorseAlphabets alphabet, 
    char inputSeparator = ' ', char outputSeparator = '/')
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | String | Texto a codificar en código Morse |
| fuente | IFont | Fuente para obtener glifos relacionados con los símbolos punto y guión |
| alfabeto | MorseAlphabets | Alfabeto del código Morse |
| inputSeparator | Carácter | Símbolo usado para separar palabras en el texto de entrada |
| outputSeparator | Carácter | Símbolo usado para separar palabras en el texto codificado |

### Valor devuelto

Glyphs(glyphId) relacionados con texto codificado, por ejemplo "... --- ..." para el texto de entrada "SOS"

### Ver también

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, char, char) {#encode_1}

Codifica texto en código Morse y devuelve el resultado como conjunto de glifos (glyphId). Se utiliza análisis heurístico para calcular el alfabeto del texto de entrada.

```csharp
public GlyphId[] Encode(string text, IFont font, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | String | Texto a codificar en código Morse |
| fuente | IFont | Fuente para obtener glifos relacionados con los símbolos punto y guión |
| inputSeparator | Carácter | Símbolo usado para separar palabras en el texto de entrada |
| outputSeparator | Carácter | Símbolo usado para separar palabras en el texto codificado |

### Valor devuelto

Glyphs(glyphId) relacionados con texto codificado, por ejemplo "... --- ..." para el texto de entrada "SOS"

### Ver también

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#encode_2}

Codifica texto en código Morse y dibuja el resultado en formato PNG.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | String | Texto a codificar en código Morse |
| fuente | IFont | Fuente para obtener glifos relacionados con los símbolos punto y guión |
| fontSize | Double | Tamaño de fuente |
| lineSpacingType | LineSpacingType | Tipo de interlineado. Número de píxeles o porcentaje de la altura de la fuente |
| lineSpacingValue | Int32 | Valor del interlineado |
| maxWidth | Int32 | Ancho máximo en píxeles para la imagen |
| alfabeto | MorseAlphabets | Alfabeto del código Morse |
| inputSeparator | Carácter | Símbolo usado para separar palabras en el texto de entrada |
| outputSeparator | Carácter | Símbolo usado para separar palabras en el texto codificado |

### Valor devuelto

Texto, codificado en código Morse, en formato PNG como flujo de bytes

### Ver también

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, char, char) {#encode_3}

Codifica texto en código Morse y dibuja el resultado en formato PNG. Se utiliza análisis heurístico para calcular el alfabeto del texto de entrada.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | String | Texto a codificar en código Morse |
| fuente | IFont | Fuente para obtener glifos relacionados con los símbolos punto y guión |
| fontSize | Double | Tamaño de fuente |
| lineSpacingType | LineSpacingType | Tipo de interlineado. Número de píxeles o porcentaje de la altura de la fuente |
| lineSpacingValue | Int32 | Valor del interlineado |
| maxWidth | Int32 | Ancho máximo en píxeles para la imagen |
| inputSeparator | Carácter | Símbolo usado para separar palabras en el texto de entrada |
| outputSeparator | Carácter | Símbolo usado para separar palabras en el texto codificado |

### Valor devuelto

Texto, codificado en código Morse, en formato PNG como flujo de bytes

### Ver también

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


