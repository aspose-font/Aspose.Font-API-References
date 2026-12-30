---
title: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace Methode"
linktitle: "DecodeFromUtf8InPlace"
second_title: "Aspose.Font für C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace Methode. Dekodiert UTF-8‑kodierten Base‑64‑Text in‑Place in C++."
type: docs
weight: 200
url: /de/cpp/system.buffers.text/base64/decodefromutf8inplace/
---
## Base64::DecodeFromUtf8InPlace method


Dekodiert UTF‑8‑kodierten Base‑64‑Text inplace.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8InPlace(Span<uint8_t> buffer, int32_t &bytesWritten)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Puffer | Span\<uint8_t\> | Der Puffer, der den UTF-8‑Base‑64‑Text enthält; bei Erfolg enthält er die dekodierten Bytes. |
| bytesWritten | int32_t\& | Die Anzahl der nach dem Dekodieren geschriebenen Bytes. |

### ReturnValue

Der Status des Vorgangs.

## Siehe auch

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
