---
title: "System::Buffers::Text::Base64::DecodeFromUtf8‑metod"
linktitle: "DecodeFromUtf8"
second_title: "Aspose.Font för C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8‑metod. Avkodar UTF‑8‑kodad base‑64‑text till ett intervall av byte i C++."
type: docs
weight: 100
url: /sv/cpp/system.buffers.text/base64/decodefromutf8/
---
## Base64::DecodeFromUtf8 method


Avkodar UTF-8-kodad base-64-text till ett spann av byte.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| källa | ReadOnlySpan\<uint8_t\> | Intervall av UTF‑8‑base‑64‑text att avkoda. |
| destination | Span\<uint8_t\> | Målintervall för de avkodade byten. |
| förbrukade | int32_t\& | Antalet källbyte som förbrukats. |
| skrivna | int32_t\& | Antalet byte som skrivits till destinationen. |

### ReturnValue

Status för operationen.

## Se även

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
