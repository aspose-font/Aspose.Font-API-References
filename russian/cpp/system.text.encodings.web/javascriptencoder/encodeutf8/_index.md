---
title: "Метод System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8"
linktitle: "EncodeUtf8"
second_title: "Aspose.Font для C++"
description: "Метод System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8. Экранирует входной диапазон UTF-8 в целевой диапазон UTF-8 в C++."
type: docs
weight: 300
url: /ru/cpp/system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8 method


Экранирует входной диапазон UTF-8 в целевой диапазон UTF-8.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Исходный текст UTF-8. |
| destination | Span\<uint8_t\> | Буфер назначения для экранированного вывода. |
| bytesConsumed | int32_t\& | Количество исходных байтов, потребленных. |
| bytesWritten | int32_t\& | Количество записанных байтов назначения. |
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
