---
title: "IFontMorseEncoder.Encode"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IFontMorseEncoder. Кодирует текст азбукой Морзе и возвращает результат в виде набора глифов (идентификаторов глифов)"
type: docs
weight: 10
url: /ru/net/aspose.font.textutils/ifontmorseencoder/encode/
---
## Encode(string, IFont, MorseAlphabets, char, char) {#encode}

Кодирует текст азбукой Морзе и возвращает результат в виде набора глифов (идентификаторы глифов).

```csharp
public GlyphId[] Encode(string text, IFont font, MorseAlphabets alphabet, 
    char inputSeparator = ' ', char outputSeparator = '/')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Текст для кодирования азбукой Морзе |
| font | IFont | Шрифт, из которого берутся глифы, связанные с символами точка и тире |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | Char | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | Char | Символ, используемый для разделения слов в закодированном тексте |

### Возвращаемое значение

Glyphs(glyphId), связанные с закодированным текстом, например "... --- ..." для входного текста "SOS"

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, char, char) {#encode_1}

Кодирует текст азбукой Морзе и возвращает результат в виде набора глифов (glyphId). Для вычисления алфавита входного текста используется эвристический анализ.

```csharp
public GlyphId[] Encode(string text, IFont font, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Текст для кодирования азбукой Морзе |
| font | IFont | Шрифт, из которого берутся глифы, связанные с символами точка и тире |
| inputSeparator | Char | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | Char | Символ, используемый для разделения слов в закодированном тексте |

### Возвращаемое значение

Glyphs(glyphId), связанные с закодированным текстом, например "... --- ..." для входного текста "SOS"

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#encode_2}

Кодирует текст азбукой Морзе и выводит результат в формате PNG.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Текст для кодирования азбукой Морзе |
| font | IFont | Шрифт, из которого берутся глифы, связанные с символами точка и тире |
| fontSize | Double | Размер шрифта |
| lineSpacingType | LineSpacingType | Тип межстрочного интервала. Количество пикселей или процент от высоты шрифта |
| lineSpacingValue | Int32 | Значение межстрочного интервала |
| maxWidth | Int32 | Максимальная ширина в пикселях для изображения |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | Char | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | Char | Символ, используемый для разделения слов в закодированном тексте |

### Возвращаемое значение

Текст, закодированный азбукой Морзе, в формате PNG в виде потока байтов

### См. также

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, char, char) {#encode_3}

Кодирует текст азбукой Морзе и выводит результат в формате PNG. Для вычисления алфавита входного текста используется эвристический анализ.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, char inputSeparator = ' ', char outputSeparator = '/')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Текст для кодирования азбукой Морзе |
| font | IFont | Шрифт, из которого берутся глифы, связанные с символами точка и тире |
| fontSize | Double | Размер шрифта |
| lineSpacingType | LineSpacingType | Тип межстрочного интервала. Количество пикселей или процент от высоты шрифта |
| lineSpacingValue | Int32 | Значение межстрочного интервала |
| maxWidth | Int32 | Максимальная ширина в пикселях для изображения |
| inputSeparator | Char | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | Char | Символ, используемый для разделения слов в закодированном тексте |

### Возвращаемое значение

Текст, закодированный азбукой Морзе, в формате PNG в виде потока байтов

### См. также

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


