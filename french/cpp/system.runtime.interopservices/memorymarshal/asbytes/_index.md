---
title: "System::Runtime::InteropServices::MemoryMarshal::AsBytes méthode"
linktitle: "AsBytes"
second_title: "Aspose.Font pour C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsBytes méthode. Convertit un Span d'un type primitif T en Span d'octets en C++."
type: docs
weight: 100
url: /fr/cpp/system.runtime.interopservices/memorymarshal/asbytes/
---
## MemoryMarshal::AsBytes method


Convertit un [Span](../../../system/span/) d'un type primitif T en [Span](../../../system/span/) d'octets.

```cpp
template<typename T> static Span<uint8_t> System::Runtime::InteropServices::MemoryMarshal::AsBytes(const Span<T> &span)
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments du span. |

| Paramètre | Type | Description |
| --- | --- | --- |
| span | const Span\<T\>\& | Le span à convertir. |

### ReturnValue

Un span d'octets représentant la même mémoire que le span original.

## Voir aussi

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
