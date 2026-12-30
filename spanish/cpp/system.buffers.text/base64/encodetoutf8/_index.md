---
title: "Método System::Buffers::Text::Base64::EncodeToUtf8"
linktitle: "EncodeToUtf8"
second_title: "Aspose.Font para C++"
description: "Método System::Buffers::Text::Base64::EncodeToUtf8. Codifica el span de bytes en texto base-64 codificado en UTF-8 en C++."
type: docs
weight: 300
url: /es/cpp/system.buffers.text/base64/encodetoutf8/
---
## Base64::EncodeToUtf8 method


Codifica el span de bytes en texto base-64 codificado en UTF-8.

```cpp
static OperationStatus System::Buffers::Text::Base64::EncodeToUtf8(ReadOnlySpan<uint8_t> source, Span<uint8_t> destination, int32_t &consumed, int32_t &written)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| origen | ReadOnlySpan\<uint8_t\> | El span de bytes a codificar. |
| destination | Span\<uint8_t\> | El segmento de destino para el texto codificado. |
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
