---
title: "System::Text::Encodings::Web::JavaScriptEncoder::Encode metodo"
linktitle: "Encode"
second_title: "Aspose.Font per C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::Encode metodo. Esegue l'escape di una sequenza di input UTF-16 in una sequenza di destinazione UTF-16 in C++."
type: docs
weight: 200
url: /it/cpp/system.text.encodings.web/javascriptencoder/encode/
---
## JavaScriptEncoder::Encode method


Esegue l'escape di un intervallo di input UTF-16 in un intervallo di destinazione UTF-16.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::Encode(ReadOnlySpan<char16_t> text, Span<char16_t> destination, int32_t &charsConsumed, int32_t &charsWritten, bool isFinalBlock)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | ReadOnlySpan\<char16_t\> | Il testo UTF-16 di origine. |
| destination | Span\<char16_t\> | Il buffer di destinazione per l'output escapato. |
| charsConsumed | int32_t\& | Il numero di caratteri sorgente consumati. |
| charsWritten | int32_t\& | Il numero di caratteri di destinazione scritti. |
| isFinalBlock | bool | Indica se questo è l'ultimo blocco di input. |

### ReturnValue

Lo stato dell'operazione.

## Vedi anche

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
