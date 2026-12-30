---
title: "Метод System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode"
linktitle: "FindFirstCharacterToEncode"
second_title: "Aspose.Font для C++"
description: "Метод System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode. Находит индекс первого символа UTF-16, который необходимо экранировать в C++."
type: docs
weight: 400
url: /ru/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencode/
---
## JavaScriptEncoder::FindFirstCharacterToEncode method


Находит индекс первого символа UTF-16, который необходимо экранировать.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t *text, int32_t textLength) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| text | const char16_t * | Текст UTF-16 для сканирования. |
| textLength | int32_t | Количество символов в **text**. |

### ReturnValue

[Index](../../../system/index/) of the first character requiring escaping, or -1 if none.

## См. также

* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
