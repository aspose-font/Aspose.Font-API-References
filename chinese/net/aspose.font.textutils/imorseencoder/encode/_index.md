---
title: "IMorseEncoder.Encode"
second_title: "Aspose.Font for .NET API 参考"
description: "IMorseEncoder 方法。通过摩尔斯电码对文本进行编码"
type: docs
weight: 10
url: /zh/net/aspose.font.textutils/imorseencoder/encode/
---
## Encode(string, MorseAlphabets, char, char) {#encode}

使用摩尔斯电码对文本进行编码。

```csharp
public string Encode(string text, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | String | 要通过摩尔斯电码编码的文本 |
| 字母表 | MorseAlphabets | 摩尔斯电码字母表 |
| inputSeparator | 字符 | 用于分隔输入文本中单词的符号 |
| outputSeparator | 字符 | 用于分隔已编码文本中单词的符号 |

### 返回值

已编码文本，例如输入文本 "SOS" 对应的 "... --- ..."

### 另请参阅

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, char, char) {#encode_1}

使用摩尔斯电码对文本进行编码。启发式分析用于计算输入文本的字母表。字母表由第一个单词决定。

```csharp
public string Encode(string text, char inputSeparator = ' ', char outputSeparator = '/')
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | String | 要通过摩尔斯电码编码的文本 |
| inputSeparator | 字符 | 用于分隔输入文本中单词的符号 |
| outputSeparator | 字符 | 用于分隔已编码文本中单词的符号 |

### 返回值

已编码文本，例如输入文本 "SOS" 对应的 "... --- ..."

### 另请参阅

* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


