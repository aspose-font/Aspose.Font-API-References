---
title: "System::CastEnumerableTo yöntemi"
linktitle: "DönüştürEnumerableİle"
second_title: "Aspose.Font C++ için"
description: "System::CastEnumerableTo yöntemi. Belirtilen enumerable nesnesinin öğelerinin farklı bir türe açıkça dönüştürülmesini C++'ta gerçekleştirir."
type: docs
weight: 16900
url: /tr/cpp/system/castenumerableto/
---
## System::CastEnumerableTo(const From\&) method


Belirtilen enumerable nesnesinin öğelerinin farklı bir türe açıkça dönüştürülmesini gerçekleştirir.

```cpp
template<class To,class From> std::enable_if<System::detail::has_method_get_Count<From>::value, Collections::Generic::ListPtr<To>>::type System::CastEnumerableTo(const From &enumerable)
```


| Parametre | Açıklama |
| --- | --- |
| Hedef | Enumerable nesnesinin öğelerinin statik olarak dönüştürüleceği tip |
| From | Enumerable nesnesinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| enumerable | const From\& | tanımlı get_Count metoduna sahip ve dönüştürülecek öğeleri içeren Enumerable nesnesinin türevidir |

### ReturnValue

Yeni bir koleksiyonun işaretçisi, **To** tipindeki öğeleri **enumerable** öğeleriyle eşdeğer olarak içerir.

## Ayrıca Bakınız

* Class [ListPtr](../../system.collections.generic/listptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::CastEnumerableTo(const From\&) method


Belirtilen enumerable nesnesinin öğelerinin farklı bir türe açıkça dönüştürülmesini gerçekleştirir.

```cpp
template<class To,class From> std::enable_if<!System::detail::has_method_get_Count<From>::value, Collections::Generic::ListPtr<To>>::type System::CastEnumerableTo(const From &enumerable)
```


| Parametre | Açıklama |
| --- | --- |
| Hedef | Enumerable nesnesinin öğelerinin statik olarak dönüştürüleceği tip |
| From | Enumerable nesnesinin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| enumerable | const From\& | Dönüştürülecek öğeleri içeren Enumerable nesnesi |

### ReturnValue

Yeni bir koleksiyonun işaretçisi, **To** tipindeki öğeleri **enumerable** öğeleriyle eşdeğer olarak içerir.

## Ayrıca Bakınız

* Class [ListPtr](../../system.collections.generic/listptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
