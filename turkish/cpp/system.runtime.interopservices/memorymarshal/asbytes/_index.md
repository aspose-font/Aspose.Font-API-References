---
title: "System::Runtime::InteropServices::MemoryMarshal::AsBytes yöntemi"
linktitle: "AsBytes"
second_title: "Aspose.Font C++ için"
description: "System::Runtime::InteropServices::MemoryMarshal::AsBytes yöntemi. C++'da bir ilkel tip T'nin Span'ını bayt Span'ına dönüştürür."
type: docs
weight: 100
url: /tr/cpp/system.runtime.interopservices/memorymarshal/asbytes/
---
## MemoryMarshal::AsBytes method


Bir [Span](../../../system/span/) bir ilkel tip T'yi [Span](../../../system/span/) baytlara dönüştürür.

```cpp
template<typename T> static Span<uint8_t> System::Runtime::InteropServices::MemoryMarshal::AsBytes(const Span<T> &span)
```


| Parametre | Açıklama |
| --- | --- |
| T | Aralıktaki öğelerin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| span | const Span\<T\>\& | Dönüştürülecek aralık. |

### ReturnValue

Orijinal aralıkla aynı belleği temsil eden bir bayt aralığı.

## Ayrıca Bakınız

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
