---
title: "System::Runtime::InteropServices::MemoryMarshal::AsBytes método"
linktitle: "AsBytes"
second_title: "Aspose.Font para C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsBytes método. Convierte un Span de un tipo primitivo T a un Span de bytes en C++."
type: docs
weight: 100
url: /es/cpp/system.runtime.interopservices/memorymarshal/asbytes/
---
## MemoryMarshal::AsBytes method


Convierte un [Span](../../../system/span/) de un tipo primitivo T a un [Span](../../../system/span/) de bytes.

```cpp
template<typename T> static Span<uint8_t> System::Runtime::InteropServices::MemoryMarshal::AsBytes(const Span<T> &span)
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de los elementos en el span. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| span | const Span\<T\>\& | El span a convertir. |

### ReturnValue

Un span de bytes que representa la misma memoria que el span original.

## Ver también

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
