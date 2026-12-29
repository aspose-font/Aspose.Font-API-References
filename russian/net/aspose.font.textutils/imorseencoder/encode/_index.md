---
title: "IMorseEncoder.Encode"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IMorseEncoder. Кодирует текст азбукой Морзе"
type: docs
weight: 10
url: /ru/net/aspose.font.textutils/imorseencoder/encode/
---
## Encode(string, MorseAlphabets, char, char) {#encode}

Кодирует текст азбукой Морзе.

```csharp
public string Encode(string text, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Текст для кодирования азбукой Морзе |
| alphabet | MorseAlphabets | Алфавит азбуки Морзе |
| inputSeparator | Char | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | Char | Символ, используемый для разделения слов в закодированном тексте |

### Возвращаемое значение

Закодированный текст, например "... --- ..." для входного текста "SOS"

### См. также

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, char, char) {#encode_1}

Кодирует текст азбукой Морзе. Для вычисления алфавита входного текста используется эвристический анализ. Алфавит выбирается по первому слову.

```csharp
public string Encode(string text, char inputSeparator = ' ', char outputSeparator = '/')
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Текст для кодирования азбукой Морзе |
| inputSeparator | Char | Символ, используемый для разделения слов во входном тексте |
| outputSeparator | Char | Символ, используемый для разделения слов в закодированном тексте |

### Возвращаемое значение

Закодированный текст, например "... --- ..." для входного текста "SOS"

### См. также

* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


