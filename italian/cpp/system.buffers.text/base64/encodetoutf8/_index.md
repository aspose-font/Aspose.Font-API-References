---
title: "Metodo System::Buffers::Text::Base64::EncodeToUtf8"
linktitle: "EncodeToUtf8"
second_title: "Aspose.Font per C++"
description: "Metodo System::Buffers::Text::Base64::EncodeToUtf8. Codifica l'intervallo di byte in testo base-64 codificato in UTF-8 in C++."
type: docs
weight: 300
url: /it/cpp/system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8 method


Codifica lo span di byte in testo base-64 codificato UTF-8.

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| origine | ReadOnlySpan\<uint8_t\> | L'intervallo di byte da codificare. |
| destination | Span\<uint8_t\> | L'intervallo di destinazione per il testo codificato. |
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
