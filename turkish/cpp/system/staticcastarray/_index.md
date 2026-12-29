---
title: "System::StaticCastArray yöntemi"
linktitle: "StaticCastArray"
second_title: "Aspose.Font C++ için"
description: "System::StaticCastArray yöntemi. Belirtilen dizinin öğelerini farklı bir türe dönüştürür. C++'ta From Boxable ve To Object[] olduğunda geçersiz kılma."
type: docs
weight: 41900
url: /tr/cpp/system/staticcastarray/
---
## System::StaticCastArray(const System::SharedPtr\<System::Array\<From\>\>\&) method


Belirtilen dizinin öğelerini farklı bir türe dönüştürür. From [Object](../object/)[] olduğunda geçersiz kılma.

```cpp
template<typename To,typename From> std::enable_if_t<!System::IsSmartPtr<From>::value &&System::IsBoxable<From>::value &&std::is_same<To, System::SharedPtr<Object>>::value, System::SharedPtr<System::Array<To>>> System::StaticCastArray(const System::SharedPtr<System::Array<From>> &from)
```


| Parametre | Açıklama |
| --- | --- |
| Hedef | Belirtilen dizinin öğelerinin dönüştürüleceği tip |
| From | Dönüştürülecek öğelerin bulunduğu dizinin öğelerinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kaynak | const System::SharedPtr\<System::Array\<From\>\>\& | Dönüştürülecek öğeleri içeren diziye işaret eden paylaşımlı gösterici |

### ReturnValue

Yeni bir diziye işaretçi, **To** tipindeki öğeleri **from** öğelerine eşdeğer olarak içerir.

## Deprecated
Geriye dönük uyumluluk için eklendi. Bunun yerine ExplicitCast kullanın.

## Ayrıca Bakınız

* Typedef [SharedPtr](../sharedptr/)
* Class [Object](../object/)
* Class [Array](../array/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::StaticCastArray(const System::SharedPtr\<System::Array\<From\>\>\&) method


Belirtilen dizinin öğelerini farklı bir türe dönüştürür. From [SmartPtr](../smartptr/) nesnesi olduğunda geçersiz kılma.

```cpp
template<typename To,typename From> std::enable_if_t<System::IsSmartPtr<From>::value, System::SharedPtr<System::Array<To>>> System::StaticCastArray(const System::SharedPtr<System::Array<From>> &from)
```


| Parametre | Açıklama |
| --- | --- |
| Hedef | Belirtilen dizinin öğelerinin dönüştürüleceği tip |
| From | Dönüştürülecek öğelerin bulunduğu dizinin öğelerinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kaynak | const System::SharedPtr\<System::Array\<From\>\>\& | Dönüştürülecek öğeleri içeren diziye işaret eden paylaşımlı gösterici |

### ReturnValue

Yeni bir diziye işaretçi, **To** tipindeki öğeleri **from** öğelerine eşdeğer olarak içerir.

## Deprecated
Geriye dönük uyumluluk için eklendi. Bunun yerine ExplicitCast kullanın.

## Ayrıca Bakınız

* Typedef [SharedPtr](../sharedptr/)
* Class [Array](../array/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
