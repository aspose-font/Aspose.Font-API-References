---
title: "System::DynamicCastArray metodu"
linktitle: "DinamikDönüştürDizi"
second_title: "Aspose.Font C++ için"
description: "System::DynamicCastArray metodu. Belirtilen dizinin öğelerini C++'ta farklı bir türe dönüştürür."
type: docs
weight: 19500
url: /tr/cpp/system/dynamiccastarray/
---
## System::DynamicCastArray method


Belirtilen dizinin öğelerini farklı bir türe dönüştürür.

```cpp
template<class To,class From> SharedPtr<Array<To>> System::DynamicCastArray(const SharedPtr<Array<From>> &from)
```


| Parametre | Açıklama |
| --- | --- |
| Hedef | Belirtilen dizinin öğelerinin dönüştürüleceği tip |
| From | Dönüştürülecek öğelerin bulunduğu dizinin öğelerinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kaynak | const SharedPtr\<Array\<From\>\>\& | Dönüştürülecek öğeleri içeren diziye işaret eden paylaşımlı gösterici |

### ReturnValue

Yeni bir diziye işaretçi, **To** tipindeki öğeleri **from** öğelerine eşdeğer olarak içerir.

## Deprecated
Geriye dönük uyumluluk için eklendi. Bunun yerine ExplicitCast kullanın.

## Ayrıca Bakınız

* Typedef [SharedPtr](../sharedptr/)
* Class [Array](../array/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
