---
title: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace metodo"
linktitle: "DecodeFromUtf8InPlace"
second_title: "Aspose.Font per C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace metodo. Decodifica il testo base-64 codificato in UTF-8 in loco in C++."
type: docs
weight: 200
url: /it/cpp/system.buffers.text/base64/decodefromutf8inplace/
---
## Base64::DecodeFromUtf8InPlace method


Decodifica testo base-64 codificato UTF-8 in loco.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8InPlace(Span<uint8_t> buffer, int32_t &bytesWritten)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| buffer | Span\<uint8_t\> | Il buffer contenente il testo base-64 codificato in UTF-8; in caso di successo contiene i byte decodificati. |
| bytesWritten | int32_t\& | Il numero di byte scritti dopo la decodifica. |

### ReturnValue

Lo stato dell'operazione.

## Vedi anche

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
