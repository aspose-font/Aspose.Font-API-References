---
title: "System::Runtime::InteropServices::MemoryMarshal::Cast yöntemi"
linktitle: "Cast"
second_title: "Aspose.Font C++ için"
description: "System::Runtime::InteropServices::MemoryMarshal::Cast yöntemi. C++'da bir ilkel tip TFrom'un Span'ını başka bir ilkel tip TTo'nun Span'ına dönüştürür."
type: docs
weight: 300
url: /tr/cpp/system.runtime.interopservices/memorymarshal/cast/
---
## MemoryMarshal::Cast method


Bir [Span](../../../system/span/) bir ilkel tip TFrom'u başka bir ilkel tip TTo'ya dönüştürür.

```cpp
template<typename TFrom,typename TTo> static Span<TTo> System::Runtime::InteropServices::MemoryMarshal::Cast(const Span<TFrom> &span)
```


| Parametre | Açıklama |
| --- | --- |
| TFrom | Aralığın kaynak tipi. |
| TTo | Aralığın hedef tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| span | const Span\<TFrom\>\& | Dönüştürülecek aralık. |

### ReturnValue

Hedef tipin bir aralığı.

## Ayrıca Bakınız

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
