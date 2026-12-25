---
title: "System::Runtime::InteropServices::MemoryMarshal::AsBytes metodo"
linktitle: "AsBytes"
second_title: "Aspose.Font per C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsBytes metodo. Converte un Span di un tipo primitivo T in un Span di byte in C++."
type: docs
weight: 100
url: /it/cpp/system.runtime.interopservices/memorymarshal/asbytes/
---
## MemoryMarshal::AsBytes method


Converte un [Span](../../../system/span/) di un tipo primitivo T in un [Span](../../../system/span/) di byte.

```cpp
template<typename T> static Span<uint8_t> System::Runtime::InteropServices::MemoryMarshal::AsBytes(const Span<T> &span)
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo degli elementi nello span. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| span | const Span\<T\>\& | Lo span da convertire. |

### ReturnValue

Uno span di byte che rappresenta la stessa memoria dello span originale.

## Vedi anche

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
