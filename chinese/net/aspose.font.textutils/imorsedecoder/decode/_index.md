---
title: "IMorseDecoder.Decode"
second_title: "Aspose.Font for .NET API 参考"
description: "IMorseDecoder 方法。解码摩尔斯电码"
type: docs
weight: 10
url: /zh/net/aspose.font.textutils/imorsedecoder/decode/
---
## IMorseDecoder.Decode method

解码摩尔斯电码。

```csharp
public string Decode(string morseText, MorseAlphabets alphabet = MorseAlphabets.Latin, 
    char inputSeparator = '/', char outputSeparator = ' ')
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| morseText | String | 摩尔斯电码编码的文本，例如 "... --- ..."（SOS） |
| 字母表 | MorseAlphabets | 摩尔斯电码字母表 |
| inputSeparator | 字符 | 用于分隔已编码文本中单词的符号 |
| outputSeparator | 字符 | 用于分隔已解码文本中单词的符号 |

### 返回值

已解码文本

### 另请参阅

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


