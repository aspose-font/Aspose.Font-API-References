---
title: "Metodo System::Buffers::Text::Base64::DecodeFromUtf8"
linktitle: "DecodeFromUtf8"
second_title: "Aspose.Font per C++"
description: "Metodo System::Buffers::Text::Base64::DecodeFromUtf8. Decodifica il testo base-64 codificato in UTF-8 in un intervallo di byte in C++."
type: docs
weight: 100
url: /it/cpp/system.buffers.text/base64/decodefromutf8/
---
## Base64::DecodeFromUtf8 method


Decodifica testo base-64 codificato UTF-8 in uno span di byte.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| origine | ReadOnlySpan\<uint8_t\> | L'intervallo di testo base-64 codificato in UTF-8 da decodificare. |
| destination | Span\<uint8_t\> | L'intervallo di destinazione per i byte decodificati. |
| consumato | int32_t\& | Il numero di byte di origine consumati. |
| scritto | int32_t\& | Il numero di byte scritti nella destinazione. |

### ReturnValue

Lo stato dell'operazione.

## Vedi anche

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
