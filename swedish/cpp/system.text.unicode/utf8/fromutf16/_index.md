---
title: "System::Text::Unicode::Utf8::FromUtf16‑metoden"
linktitle: "FromUtf16"
second_title: "Aspose.Font för C++"
description: "System::Text::Unicode::Utf8::FromUtf16‑metoden. Konverterar ett intervall av UTF‑16‑tecken till ett intervall av UTF‑8‑byte i C++."
type: docs
weight: 100
url: /sv/cpp/system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16 method


Konverterar ett intervall av UTF-16-tecken till ett intervall av UTF-8-byte.

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| källa | ReadOnlySpan\<char16_t\> | UTF‑16‑källtecknen. |
| destination | Span\<uint8_t\> | Destinationsbufferten för UTF-8-byterna. |
| charsRead | int32_t\& | Antalet källtecken som konsumerats. |
| bytesWritten | int32_t\& | Antalet destinationsbyte som skrivits. |
| replaceInvalidSequences | bool | Om ogiltiga sekvenser ska ersättas med ersättningskaraktären. |
| isFinalBlock | bool | Om detta är det sista blocket av indata. |

### ReturnValue

Operationens status.

## Se även

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Font for C++](../../../)
