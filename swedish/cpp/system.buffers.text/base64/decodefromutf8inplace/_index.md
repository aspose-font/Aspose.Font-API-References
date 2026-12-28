---
title: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace metod"
linktitle: "DecodeFromUtf8InPlace"
second_title: "Aspose.Font för C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace metod. Avkodar UTF-8-kodad base-64-text på plats i C++."
type: docs
weight: 200
url: /sv/cpp/system.buffers.text/base64/decodefromutf8inplace/
---
## Base64::DecodeFromUtf8InPlace method


Avkodar UTF-8-kodad base-64-text på plats.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8InPlace(Span<uint8_t> buffer, int32_t &bytesWritten)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| buffer | Span\<uint8_t\> | Bufferten som innehåller UTF-8 base-64-texten; vid lyckat resultat innehåller den de avkodade byten. |
| bytesWritten | int32_t\& | Antalet byte som skrivits efter avkodning. |

### ReturnValue

Status för operationen.

## Se även

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
