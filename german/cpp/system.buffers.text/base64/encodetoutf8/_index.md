---
title: "System::Buffers::Text::Base64::EncodeToUtf8-Methode"
linktitle: "EncodeToUtf8"
second_title: "Aspose.Font für C++"
description: "System::Buffers::Text::Base64::EncodeToUtf8-Methode. Kodiert den Byte-Span in UTF-8-kodierten Base-64-Text in C++."
type: docs
weight: 300
url: /de/cpp/system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8 method


Kodiert die Byte‑Spanne in UTF‑8‑kodierten Base‑64‑Text.

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Quelle | ReadOnlySpan\<uint8_t\> | Der Span der zu kodierenden Bytes. |
| destination | Span\<uint8_t\> | Der Ziel-Span für den kodierten Text. |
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
