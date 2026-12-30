---
title: "Metodo System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8"
linktitle: "EncodeUtf8"
second_title: "Aspose.Font per C++"
description: "Metodo System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8. Esegue l'escape di un intervallo di input UTF-8 in un intervallo di destinazione UTF-8 in C++."
type: docs
weight: 300
url: /it/cpp/system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8 method


Esegue l'escape di un intervallo di input UTF-8 in un intervallo di destinazione UTF-8.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | Il testo UTF-8 di origine. |
| destination | Span\<uint8_t\> | Il buffer di destinazione per l'output escapato. |
| bytesConsumed | int32_t\& | Il numero di byte di origine consumati. |
| bytesWritten | int32_t\& | Il numero di byte di destinazione scritti. |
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
