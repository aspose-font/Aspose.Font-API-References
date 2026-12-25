---
title: "System::Runtime::InteropServices::MemoryMarshal::Cast-Methode"
linktitle: "Cast"
second_title: "Aspose.Font für C++"
description: "System::Runtime::InteropServices::MemoryMarshal::Cast-Methode. Castet einen Span eines primitiven Typs TFrom zu einem anderen primitiven Typ TTo in C++."
type: docs
weight: 300
url: /de/cpp/system.runtime.interopservices/memorymarshal/cast/
---
## MemoryMarshal::Cast method


Castet einen [Span](../../../system/span/) eines primitiven Typs TFrom zu einem anderen primitiven Typ TTo.

```cpp
template<typename TFrom,typename TTo> static Span<TTo> System::Runtime::InteropServices::MemoryMarshal::Cast(const Span<TFrom> &span)
```


| Parameter | Beschreibung |
| --- | --- |
| TFrom | Der Quelltyp des Span. |
| TTo | Der Zieltyp des Span. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| span | const Span\<TFrom\>\& | Der zu castende Span. |

### ReturnValue

Ein Span des Zieltyps.

## Siehe auch

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
