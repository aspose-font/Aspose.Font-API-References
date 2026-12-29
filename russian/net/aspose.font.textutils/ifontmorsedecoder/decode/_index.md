---
title: "IFontMorseDecoder.Decode"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IFontMorseDecoder. Расшифровывает код Морзе в глифы указанного шрифта"
type: docs
weight: 10
url: /ru/net/aspose.font.textutils/ifontmorsedecoder/decode/
---
## Decode(string, IFont, MorseAlphabets, char, char) {#decode}

Расшифровывает азбуку Морзе в глифы указанного шрифта.

```csharp
public GlyphId[] Decode(string morseText, IFont font, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| morseText | String | Текст, закодированный азбукой Морзе, например текст "... --- ..." (SOS) |
| font | IFont | Шрифт, из которого берутся глифы, связанные с расшифрованным текстом |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | Char | Символ, используемый для разделения слов в закодированном тексте |
| outputSeparator | Char | Символ, используемый для разделения слов в расшифрованном тексте |

### Возвращаемое значение

Глифы (идентификаторы глифов), связанные с расшифрованным текстом

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Decode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#decode_1}

Расшифровывает азбуку Морзе и выводит результат в формате PNG.

```csharp
public Stream Decode(string morseText, IFont font, double fontSize, 
    LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| morseText | String | Текст, закодированный азбукой Морзе, например текст "... --- ..." (SOS) |
| font | IFont | Шрифт, из которого берутся глифы, связанные с расшифрованным текстом |
| fontSize | Double | Размер шрифта |
| lineSpacingType | LineSpacingType | Тип межстрочного интервала. Количество пикселей или процент от высоты шрифта |
| lineSpacingValue | Int32 | Значение межстрочного интервала |
| maxWidth | Int32 | Максимальная ширина в пикселях для изображения |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | Char | Символ, используемый для разделения слов в закодированном тексте |
| outputSeparator | Char | Символ, используемый для разделения слов в расшифрованном тексте |

### Возвращаемое значение

Расшифрованный текст в формате PNG в виде потока байтов

### См. также

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


