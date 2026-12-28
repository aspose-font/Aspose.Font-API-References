---
title: "System::ConstCast yöntemi"
linktitle: "ConstDönüştür"
second_title: "Aspose.Font C++ için"
description: "System::ConstCast yöntemi. C++'da kullanımdan kaldırılmış dönüşümlerin sonu."
type: docs
weight: 17600
url: /tr/cpp/system/constcast/
---
## System::ConstCast method


Kullanımdan kaldırılmış dönüşümlerin sonu.

```cpp
template<typename TTo,typename TFrom> CastResult<TTo>::type System::ConstCast(const SmartPtr<TFrom> &obj)
```


| Parametre | Açıklama |
| --- | --- |
| TTo | Hedef işaret edilen tür. |
| TFrom | Kaynak işaret edilen tür. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const SmartPtr\<TFrom\>\& | Kaynak gösterici. |

### ReturnValue

Dönüşüm izinliyse dönüşüm sonucunu, aksi takdirde nullptr döndürür.
## Açıklamalar


[SmartPtr](../smartptr/) nesneleri üzerinde const dönüşüm gerçekleştirir.
## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
