---
title: "System::ForceStaticCast yöntemi"
linktitle: "ZorlaStatikDönüştür"
second_title: "Aspose.Font C++ için"
description: "System::ForceStaticCast yöntemi. C++'ta SmartPtr nesneleri üzerinde gerçek static cast gerçekleştirir."
type: docs
weight: 22000
url: /tr/cpp/system/forcestaticcast/
---
## System::ForceStaticCast method


[SmartPtr](../smartptr/) nesneleri üzerinde gerçek static cast gerçekleştirir.

```cpp
template<typename TTo,typename TFrom> CastResult<TTo>::type System::ForceStaticCast(SmartPtr<TFrom> const &obj)
```


| Parametre | Açıklama |
| --- | --- |
| TTo | Hedef işaret edilen tür. |
| TFrom | Kaynak işaret edilen tür. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Kaynak gösterici. |

### ReturnValue

Dönüştürme izinliyse sonucu dönüştür, aksi takdirde davranış tanımsızdır.

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
