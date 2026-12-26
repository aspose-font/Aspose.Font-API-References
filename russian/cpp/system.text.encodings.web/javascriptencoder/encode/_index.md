---
title: "System::Text::Encodings::Web::JavaScriptEncoder::Encode метод"
linktitle: "Encode"
second_title: "Aspose.Font для C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::Encode метод. Экранирует входной диапазон UTF-16 в диапазон назначения UTF-16 в C++."
type: docs
weight: 200
url: /ru/cpp/system.text.encodings.web/javascriptencoder/encode/
---
## JavaScriptEncoder::Encode method


Экранирует входной диапазон UTF-16 в целевой диапазон UTF-16.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::Encode(ReadOnlySpan<char16_t> text, Span<char16_t> destination, int32_t &charsConsumed, int32_t &charsWritten, bool isFinalBlock)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| text | ReadOnlySpan\<char16_t\> | Исходный текст UTF-16. |
| destination | Span\<char16_t\> | Буфер назначения для экранированного вывода. |
| charsConsumed | int32_t\& | Количество исходных символов, потреблённых. |
| charsWritten | int32_t\& | Количество записанных символов назначения. |
| isFinalBlock | bool | Является ли это последним блоком ввода. |

### ReturnValue

Состояние операции.

## См. также

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
