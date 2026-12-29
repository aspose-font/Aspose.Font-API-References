---
title: "System::Text::Encodings::Web::JavaScriptEncoder::Encode método"
linktitle: "Encode"
second_title: "Aspose.Font para C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder::Encode método. Escapa un span de entrada UTF-16 a un span de destino UTF-16 en C++."
type: docs
weight: 200
url: /es/cpp/system.text.encodings.web/javascriptencoder/encode/
---
## JavaScriptEncoder::Encode method


Escapa un segmento de entrada UTF-16 a un segmento de destino UTF-16.

```cpp
Buffers::OperationStatus System::Text::Encodings::Web::JavaScriptEncoder::Encode(ReadOnlySpan<char16_t> text, Span<char16_t> destination, int32_t &charsConsumed, int32_t &charsWritten, bool isFinalBlock)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | ReadOnlySpan\<char16_t\> | El texto UTF-16 de origen. |
| destination | Span\<char16_t\> | El búfer de destino para la salida escapada. |
| charsConsumed | int32_t\& | El número de caracteres fuente consumidos. |
| charsWritten | int32_t\& | El número de caracteres de destino escritos. |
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
