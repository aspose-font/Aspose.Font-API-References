---
title: "Метод System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8"
linktitle: "FindFirstCharacterToEncodeUtf8"
second_title: "Aspose.Font для C++"
description: "Метод System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8. Находит индекс первого байта UTF-8, который необходимо экранировать в C++."
type: docs
weight: 500
url: /ru/cpp/system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8 method


Находит индекс первого байта UTF-8, который необходимо экранировать.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Текст UTF-8 для сканирования. |

### ReturnValue

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## См. также

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
