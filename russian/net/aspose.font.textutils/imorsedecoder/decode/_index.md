---
title: "IMorseDecoder.Decode"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IMorseDecoder. Расшифровывает код Морзе"
type: docs
weight: 10
url: /ru/net/aspose.font.textutils/imorsedecoder/decode/
---
## IMorseDecoder.Decode method

Расшифровывает код Морзе.

```csharp
public string Decode(string morseText, MorseAlphabets alphabet = MorseAlphabets.Latin, 
    char inputSeparator = '/', char outputSeparator = ' ')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| morseText | String | Текст, закодированный азбукой Морзе, например текст "... --- ..." (SOS) |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | Char | Символ, используемый для разделения слов в закодированном тексте |
| outputSeparator | Char | Символ, используемый для разделения слов в расшифрованном тексте |

### Возвращаемое значение

Расшифрованный текст

### См. также

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


