---
title: "Метод System::Buffers::Text::Base64::DecodeFromUtf8"
linktitle: "DecodeFromUtf8"
second_title: "Aspose.Font для C++"
description: "Метод System::Buffers::Text::Base64::DecodeFromUtf8. Декодирует текст base-64, закодированный в UTF-8, в диапазон байтов в C++."
type: docs
weight: 100
url: /ru/cpp/system.buffers.text/base64/decodefromutf8/
---
## Base64::DecodeFromUtf8 method


Декодирует UTF-8‑закодированный текст base-64 в диапазон байтов.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| source | ReadOnlySpan\<uint8_t\> | Диапазон текста base-64 в UTF-8 для декодирования. |
| destination | Span\<uint8_t\> | Целевой диапазон для декодированных байтов. |
| потреблено | int32_t\& | Количество исходных байтов, потребленных. |
| записано | int32_t\& | Количество байтов, записанных в целевой диапазон. |

### ReturnValue

Статус операции.

## См. также

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
