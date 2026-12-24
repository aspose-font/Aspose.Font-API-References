---
title: "System::Buffers::Text::Base64::DecodeFromUtf8-Methode"
linktitle: "DecodeFromUtf8"
second_title: "Aspose.Font für C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8-Methode. Dekodiert UTF-8-kodierten Base-64-Text in einen Byte-Span in C++."
type: docs
weight: 100
url: /de/cpp/system.buffers.text/base64/decodefromutf8/
---
## Base64::DecodeFromUtf8 method


Dekodiert UTF‑8‑kodierten Base‑64‑Text in eine Byte‑Spanne.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Quelle | ReadOnlySpan\<uint8_t\> | Der Span des zu dekodierenden UTF-8-Base-64-Texts. |
| destination | Span\<uint8_t\> | Der Ziel-Span für die dekodierten Bytes. |
| verbraucht | int32_t\& | Die Anzahl der verbrauchten Quellbytes. |
| geschrieben | int32_t\& | Die Anzahl der in das Ziel geschriebenen Bytes. |

### ReturnValue

Der Status des Vorgangs.

## Siehe auch

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
