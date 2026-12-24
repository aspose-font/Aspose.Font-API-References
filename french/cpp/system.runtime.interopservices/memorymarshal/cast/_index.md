---
title: "System::Runtime::InteropServices::MemoryMarshal::Cast méthode"
linktitle: "Cast"
second_title: "Aspose.Font pour C++"
description: "System::Runtime::InteropServices::MemoryMarshal::Cast méthode. Convertit un Span d'un type primitif TFrom en un autre type primitif TTo en C++."
type: docs
weight: 300
url: /fr/cpp/system.runtime.interopservices/memorymarshal/cast/
---
## MemoryMarshal::Cast method


Convertit un [Span](../../../system/span/) d'un type primitif TFrom en un autre type primitif TTo.

```cpp
template<typename TFrom,typename TTo> static Span<TTo> System::Runtime::InteropServices::MemoryMarshal::Cast(const Span<TFrom> &span)
```


| Paramètre | Description |
| --- | --- |
| TFrom | Le type source du span. |
| TTo | Le type cible du span. |

| Paramètre | Type | Description |
| --- | --- | --- |
| span | const Span\<TFrom\>\& | Le span à convertir. |

### ReturnValue

Un span du type cible.

## Voir aussi

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
