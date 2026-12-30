---
title: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8‑metod"
linktitle: "EncodeUtf8"
second_title: "Aspose.Font för C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8‑metod. Kodar om ett UTF-8‑indata‑spann till ett UTF-8‑destinations‑spann i C++."
type: docs
weight: 300
url: /sv/cpp/system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8 method


Escapar en UTF-8-indataintervall till ett UTF-8-utdataintervall.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Käll‑UTF-8‑texten. |
| destination | Span\<uint8_t\> | Destinationsbufferten för den kodade utdata. |
| bytesConsumed | int32_t\& | Antalet källbyte som förbrukats. |
| bytesWritten | int32_t\& | Antalet destinationsbyte som skrivits. |
| isFinalBlock | bool | Om detta är det sista blocket av indata. |

### ReturnValue

Operationens status.

## Se även

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
