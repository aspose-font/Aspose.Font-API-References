---
title: "System::Text::Encodings::Web::JavaScriptEncoder::Encode metod"
linktitle: "Koda"
second_title: "Aspose.Font för C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::Encode metod. Escapetar ett UTF-16-indataområde till ett UTF-16-målområde i C++."
type: docs
weight: 200
url: /sv/cpp/system.text.encodings.web/javascriptencoder/encode/
---
## JavaScriptEncoder::Encode method


Escapar en UTF-16-indataintervall till ett UTF-16-utdataintervall.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::Encode(ReadOnlySpan<char16_t> text, Span<char16_t> destination, int32_t &charsConsumed, int32_t &charsWritten, bool isFinalBlock)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | ReadOnlySpan\<char16_t\> | Käll-UTF-16-texten. |
| destination | Span\<char16_t\> | Destinationsbufferten för den kodade utdata. |
| charsConsumed | int32_t\& | Antalet källtecken som konsumerats. |
| charsWritten | int32_t\& | Antalet destinationstecken som skrivits. |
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
