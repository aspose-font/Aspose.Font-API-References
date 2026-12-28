---
title: "IFontMorseEncoder.Encode"
second_title: "Aspose.Font for .NET API 参考"
description: "IFontMorseEncoder 方法。通过摩尔斯电码对文本进行编码，并将结果作为字形集合（字形标识符）返回"
type: docs
weight: 10
url: /zh/net/aspose.font.textutils/ifontmorseencoder/encode/
---
## Encode(string, IFont, MorseAlphabets, char, char) {#encode}

通过莫尔斯电码编码文本，并返回字形标识符集合作为结果。

```csharp
public GlyphId[] Encode(string text, IFont font, MorseAlphabets alphabet, 
    char inputSeparator = ' ', char outputSeparator = '/')
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | String | 要通过摩尔斯电码编码的文本 |
| 字体 | IFont | 用于获取点和划符号相关字形的字体 |
| 字母表 | MorseAlphabets | 摩尔斯电码字母表 |
| inputSeparator | 字符 | 用于分隔输入文本中单词的符号 |
| outputSeparator | 字符 | 用于分隔已编码文本中单词的符号 |

### 返回值

已编码文本相关的字形（glyphId），例如输入文本 "SOS" 对应的 "... --- ..."

### 另请参阅

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, char, char) {#encode_1}

将文本以莫尔斯电码编码，并返回字形集合（glyphId）作为结果。使用启发式分析来计算输入文本的字母表。

```csharp
public GlyphId[] Encode(string text, IFont font, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | String | 要通过摩尔斯电码编码的文本 |
| 字体 | IFont | 用于获取点和划符号相关字形的字体 |
| inputSeparator | 字符 | 用于分隔输入文本中单词的符号 |
| outputSeparator | 字符 | 用于分隔已编码文本中单词的符号 |

### 返回值

已编码文本相关的字形（glyphId），例如输入文本 "SOS" 对应的 "... --- ..."

### 另请参阅

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#encode_2}

通过莫尔斯电码编码文本并以 PNG 格式绘制结果。

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | String | 要通过摩尔斯电码编码的文本 |
| 字体 | IFont | 用于获取点和划符号相关字形的字体 |
| fontSize | 双精度 | 字体大小 |
| lineSpacingType | LineSpacingType | 行间距类型。像素数或字体高度的百分比 |
| lineSpacingValue | Int32 | 行间距的数值 |
| maxWidth | Int32 | 图像的最大像素宽度 |
| 字母表 | MorseAlphabets | 摩尔斯电码字母表 |
| inputSeparator | 字符 | 用于分隔输入文本中单词的符号 |
| outputSeparator | 字符 | 用于分隔已编码文本中单词的符号 |

### 返回值

已通过摩尔斯电码编码的文本的 PNG 格式字节流

### 另请参阅

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, char, char) {#encode_3}

将文本以莫尔斯电码编码并以 PNG 格式绘制结果。使用启发式分析来计算输入文本的字母表。

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, char inputSeparator = ' ', char outputSeparator = '/')
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | String | 要通过摩尔斯电码编码的文本 |
| 字体 | IFont | 用于获取点和划符号相关字形的字体 |
| fontSize | 双精度 | 字体大小 |
| lineSpacingType | LineSpacingType | 行间距类型。像素数或字体高度的百分比 |
| lineSpacingValue | Int32 | 行间距的数值 |
| maxWidth | Int32 | 图像的最大像素宽度 |
| inputSeparator | 字符 | 用于分隔输入文本中单词的符号 |
| outputSeparator | 字符 | 用于分隔已编码文本中单词的符号 |

### 返回值

已通过摩尔斯电码编码的文本的 PNG 格式字节流

### 另请参阅

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


