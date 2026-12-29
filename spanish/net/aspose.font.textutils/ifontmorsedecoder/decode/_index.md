---
title: "IFontMorseDecoder.Decode"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método IFontMorseDecoder. Descifra código Morse en glifos de la fuente especificada"
type: docs
weight: 10
url: /es/net/aspose.font.textutils/ifontmorsedecoder/decode/
---
## Decode(string, IFont, MorseAlphabets, char, char) {#decode}

Descifra código Morse en glifos de la fuente especificada.

```csharp
public GlyphId[] Decode(string morseText, IFont font, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| morseText | String | Texto codificado en código Morse, por ejemplo texto como "... --- ..." (SOS) |
| fuente | IFont | Fuente de la cual obtener los glifos relacionados con el texto decodificado |
| alfabeto | MorseAlphabets | Alfabeto del código Morse |
| inputSeparator | Carácter | Símbolo usado para separar palabras en el texto codificado |
| outputSeparator | Carácter | Símbolo usado para separar palabras en el texto decodificado |

### Valor devuelto

Glifos (identificadores de glifos) relacionados con el texto decodificado

### Ver también

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Decode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#decode_1}

Descifra código Morse y dibuja el resultado en formato PNG.

```csharp
public Stream Decode(string morseText, IFont font, double fontSize, 
    LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| morseText | String | Texto codificado en código Morse, por ejemplo texto como "... --- ..." (SOS) |
| fuente | IFont | Fuente de la cual obtener los glifos relacionados con el texto decodificado |
| fontSize | Double | Tamaño de fuente |
| lineSpacingType | LineSpacingType | Tipo de interlineado. Número de píxeles o porcentaje de la altura de la fuente |
| lineSpacingValue | Int32 | Valor del interlineado |
| maxWidth | Int32 | Ancho máximo en píxeles para la imagen |
| alfabeto | MorseAlphabets | Alfabeto del código Morse |
| inputSeparator | Carácter | Símbolo usado para separar palabras en el texto codificado |
| outputSeparator | Carácter | Símbolo usado para separar palabras en el texto decodificado |

### Valor devuelto

Texto decodificado en formato PNG como flujo de bytes

### Ver también

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


