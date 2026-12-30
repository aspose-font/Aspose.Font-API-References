---
title: "System::Runtime::InteropServices::MemoryMarshal::Cast metod"
linktitle: "Cast"
second_title: "Aspose.Font för C++"
description: "System::Runtime::InteropServices::MemoryMarshal::Cast metod. Kastar ett Span av en primitiv typ TFrom till en annan primitiv typ TTo i C++."
type: docs
weight: 300
url: /sv/cpp/system.runtime.interopservices/memorymarshal/cast/
---
## MemoryMarshal::Cast method


Kastar ett [Span](../../../system/span/) av en primitiv typ TFrom till en annan primitiv typ TTo.

```cpp
template<typename TFrom,typename TTo> static Span<TTo> System::Runtime::InteropServices::MemoryMarshal::Cast(const Span<TFrom> &span)
```


| Parameter | Beskrivning |
| --- | --- |
| TFrom | Källtypen för spanet. |
| TTo | Måltypen för spanet. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| span | const Span\<TFrom\>\& | Span att kasta. |

### ReturnValue

Ett span av måltypen.

## Se även

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
