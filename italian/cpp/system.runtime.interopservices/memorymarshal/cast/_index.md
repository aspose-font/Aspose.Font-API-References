---
title: "System::Runtime::InteropServices::MemoryMarshal::Cast metodo"
linktitle: "Cast"
second_title: "Aspose.Font per C++"
description: "System::Runtime::InteropServices::MemoryMarshal::Cast metodo. Converte un Span di un tipo primitivo TFrom in un altro tipo primitivo TTo in C++."
type: docs
weight: 300
url: /it/cpp/system.runtime.interopservices/memorymarshal/cast/
---
## MemoryMarshal::Cast method


Converte un [Span](../../../system/span/) di un tipo primitivo TFrom in un altro tipo primitivo TTo.

```cpp
template<typename TFrom,typename TTo> static Span<TTo> System::Runtime::InteropServices::MemoryMarshal::Cast(const Span<TFrom> &span)
```


| Parametro | Descrizione |
| --- | --- |
| TFrom | Il tipo di origine dello span. |
| TTo | Il tipo di destinazione dello span. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| span | const Span\<TFrom\>\& | Lo span da convertire. |

### ReturnValue

Uno span del tipo di destinazione.

## Vedi anche

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
