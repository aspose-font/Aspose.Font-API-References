---
title: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace метод"
linktitle: "DecodeFromUtf8InPlace"
second_title: "Aspose.Font для C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace метод. Декодирует UTF-8‑закодированный base-64 текст на месте в C++."
type: docs
weight: 200
url: /ru/cpp/system.buffers.text/base64/decodefromutf8inplace/
---
## Base64::DecodeFromUtf8InPlace method


Декодирует UTF-8‑закодированный текст base-64 на месте.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8InPlace(Span<uint8_t> buffer, int32_t &bytesWritten)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| буфер | Span\<uint8_t\> | Буфер, содержащий текст base-64 в кодировке UTF-8; при успешном выполнении содержит декодированные байты. |
| bytesWritten | int32_t\& | Количество байтов, записанных после декодирования. |

### ReturnValue

Статус операции.

## См. также

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
