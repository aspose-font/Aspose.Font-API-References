---
title: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace método"
linktitle: "DecodeFromUtf8InPlace"
second_title: "Aspose.Font para C++"
description: "System::Buffers::Text::Base64::DecodeFromUtf8InPlace método. Decodifica texto base-64 codificado en UTF-8 in situ en C++."
type: docs
weight: 200
url: /es/cpp/system.buffers.text/base64/decodefromutf8inplace/
---
## Base64::DecodeFromUtf8InPlace method


Decodifica texto base-64 codificado en UTF-8 en el mismo lugar.

```cpp
static OperationStatus System::Buffers::Text::Base64::DecodeFromUtf8InPlace(Span<uint8_t> buffer, int32_t &bytesWritten)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| búfer | Span\<uint8_t\> | El búfer que contiene el texto base-64 UTF-8; si tiene éxito, contiene los bytes decodificados. |
| bytesWritten | int32_t\& | El número de bytes escritos después de la decodificación. |

### ReturnValue

El estado de la operación.

## Ver también

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [Span](../../../system/span/)
* Class [Base64](../)
* Namespace [System::Buffers::Text](../../)
* Library [Aspose.Font for C++](../../../)
