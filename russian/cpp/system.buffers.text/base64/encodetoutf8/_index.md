---
title: "Метод System::Buffers::Text::Base64::EncodeToUtf8"
linktitle: "EncodeToUtf8"
second_title: "Aspose.Font для C++"
description: "Метод System::Buffers::Text::Base64::EncodeToUtf8. Кодирует диапазон байтов в текст base-64, закодированный в UTF-8, в C++."
type: docs
weight: 300
url: /ru/cpp/system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8 method


Кодирует диапазон байтов в UTF-8‑закодированный текст base-64.

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| source | ReadOnlySpan\<uint8_t\> | Диапазон байтов для кодирования. |
| destination | Span\<uint8_t\> | Целевой диапазон для закодированного текста. |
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
