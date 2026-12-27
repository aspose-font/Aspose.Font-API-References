---
title: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 método"
linktitle: "EncodeUtf8"
second_title: "Aspose.Font para C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8 método. Escapa un segmento de entrada UTF-8 a un segmento de destino UTF-8 en C++."
type: docs
weight: 300
url: /es/cpp/system.text.encodings.web/javascriptencoder/encodeutf8/
---
## JavaScriptEncoder::EncodeUtf8 method


Escapa un segmento de entrada UTF-8 a un segmento de destino UTF-8.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::EncodeUtf8(ReadOnlySpan<uint8_t> utf8Text, Span<uint8_t> destination, int32_t &bytesConsumed, int32_t &bytesWritten, bool isFinalBlock)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| utf8Text | ReadOnlySpan\<uint8_t\> | El texto UTF-8 de origen. |
| destination | Span\<uint8_t\> | El búfer de destino para la salida escapada. |
| bytesConsumed | int32_t\& | El número de bytes de origen consumidos. |
| bytesWritten | int32_t\& | El número de bytes de destino escritos. |
| isFinalBlock | bool | Indica si este es el bloque final de entrada. |

### ReturnValue

El estado de la operación.

## Ver también

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Font for C++](../../../)
