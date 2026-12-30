---
title: "Método System::Text::Unicode::Utf8::FromUtf16"
linktitle: "FromUtf16"
second_title: "Aspose.Font para C++"
description: "Método System::Text::Unicode::Utf8::FromUtf16. Convierte un span de caracteres UTF-16 en un span de bytes UTF-8 en C++."
type: docs
weight: 100
url: /es/cpp/system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16 method


Convierte un rango de caracteres UTF-16 en un rango de bytes UTF-8.

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| origen | ReadOnlySpan\<char16_t\> | Los caracteres fuente UTF-16. |
| destination | Span\<uint8_t\> | El búfer de destino para los bytes UTF-8. |
| charsRead | int32_t\& | El número de caracteres fuente consumidos. |
| bytesWritten | int32_t\& | El número de bytes de destino escritos. |
| replaceInvalidSequences | bool | Indica si se deben reemplazar las secuencias inválidas con el carácter de reemplazo. |
| isFinalBlock | bool | Indica si este es el bloque final de entrada. |

### ReturnValue

El estado de la operación.

## Ver también

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Font for C++](../../../)
