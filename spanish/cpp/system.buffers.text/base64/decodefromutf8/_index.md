---
title: "Método System::Buffers::Text::Base64::DecodeFromUtf8"
linktitle: "DecodeFromUtf8"
second_title: "Aspose.Font para C++"
description: "Método System::Buffers::Text::Base64::DecodeFromUtf8. Decodifica texto base-64 codificado en UTF-8 a un span de bytes en C++."
type: docs
weight: 100
url: /es/cpp/system.buffers.text/base64/decodefromutf8/
---
## Base64::DecodeFromUtf8 method


Decodifica texto base-64 codificado en UTF-8 en un span de bytes.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| origen | ReadOnlySpan\<uint8_t\> | El span de texto base-64 codificado en UTF-8 a decodificar. |
| destination | Span\<uint8_t\> | El span de destino para los bytes decodificados. |
| consumidos | int32_t\& | El número de bytes de origen consumidos. |
| escritos | int32_t\& | El número de bytes escritos en el destino. |

### ReturnValue

El estado de la operación.

## Ver también

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
