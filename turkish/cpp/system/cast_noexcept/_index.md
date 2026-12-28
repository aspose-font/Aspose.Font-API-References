---
title: "System::Cast_noexcept yöntemi"
linktitle: "Dönüştür_noexcept"
second_title: "Aspose.Font C++ için"
description: "System::Cast_noexcept yöntemi. C++'ta SmartPtr nesneleri üzerinde dönüşüm (cast) gerçekleştirir."
type: docs
weight: 16800
url: /tr/cpp/system/cast_noexcept/
---
## System::Cast_noexcept method


[SmartPtr](../smartptr/) nesneleri üzerinde dönüşüm (cast) gerçekleştirir.

```cpp
template<typename TTo,typename TFrom> std::enable_if<!IsExceptionWrapper<TTo>::value, typenameCastResult<TTo>::type>::type System::Cast_noexcept(SmartPtr<TFrom> const &obj)
```


| Parametre | Açıklama |
| --- | --- |
| TTo | Hedef işaret edilen tür. |
| TFrom | Kaynak işaret edilen tür. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Kaynak gösterici. |

### ReturnValue

Dönüşüm izinliyse dönüşüm sonucunu, aksi takdirde nullptr döndürür.

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
