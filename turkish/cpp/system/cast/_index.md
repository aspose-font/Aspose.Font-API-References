---
title: "System::Cast method"
linktitle: "Cast"
second_title: "Aspose.Font C++ için"
description: "System::Cast yöntemi. C++'ta SmartPtr nesneleri üzerinde dönüşüm (cast) gerçekleştirir."
type: docs
weight: 16700
url: /tr/cpp/system/cast/
---
## System::Cast method


[SmartPtr](../smartptr/) nesneleri üzerinde dönüşüm (cast) gerçekleştirir.

```cpp
template<typename TTo,typename TFrom> std::enable_if<!IsExceptionWrapper<TTo>::value, typenameCastResult<TTo>::type>::type System::Cast(SmartPtr<TFrom> const &obj)
```


| Parametre | Açıklama |
| --- | --- |
| TTo | Hedef işaret edilen tür. |
| TFrom | Kaynak işaret edilen tür. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Kaynak gösterici. |

### ReturnValue

Dönüşüm izinliyse dönüşüm sonucunu al.

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
