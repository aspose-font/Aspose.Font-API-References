---
title: "System::Runtime::InteropServices::MemoryMarshal::Cast método"
linktitle: "Cast"
second_title: "Aspose.Font para C++"
description: "System::Runtime::InteropServices::MemoryMarshal::Cast método. Convierte un Span de un tipo primitivo TFrom a otro tipo primitivo TTo en C++."
type: docs
weight: 300
url: /es/cpp/system.runtime.interopservices/memorymarshal/cast/
---
## MemoryMarshal::Cast method


Convierte un [Span](../../../system/span/) de un tipo primitivo TFrom a otro tipo primitivo TTo.

```cpp
template<typename TFrom,typename TTo> static Span<TTo> System::Runtime::InteropServices::MemoryMarshal::Cast(const Span<TFrom> &span)
```


| Parámetro | Descripción |
| --- | --- |
| TFrom | El tipo de origen del span. |
| TTo | El tipo de destino del span. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| span | const Span\<TFrom\>\& | El span a convertir. |

### ReturnValue

Un span del tipo de destino.

## Ver también

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
