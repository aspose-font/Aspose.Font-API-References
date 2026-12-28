---
title: "System::Collections::Generic::IEnumerable::LINQ_OrderByDescending yöntemi"
linktitle: "LINQ_OrderByDescending"
second_title: "Aspose.Font C++ için"
description: "C++'da System::Collections::Generic::IEnumerable sınıfının LINQ_OrderByDescending yöntemini nasıl kullanılır."
type: docs
weight: 2600
url: /tr/cpp/system.collections.generic/ienumerable/linq_orderbydescending/
---
## IEnumerable::LINQ_OrderByDescending(const Func\<Source, Key\>\&) method




```cpp
template<typename Key> SharedPtr<Linq::IOrderedEnumerable<Source>> System::Collections::Generic::IEnumerable<T>::LINQ_OrderByDescending(const Func<Source, Key> &keySelector)
```

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IOrderedEnumerable](../../../system.linq/iorderedenumerable/)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_OrderByDescending(const Func\<T, Key\>\&) method


keySelector tarafından seçilen anahtar değerlerine göre bir dizinin öğelerini azalan sırada sıralar.

```cpp
template<typename Key> SharedPtr<Linq::IOrderedEnumerable<T>> System::Collections::Generic::IEnumerable<T>::LINQ_OrderByDescending(const Func<T, Key> &keySelector)
```


| Parametre | Açıklama |
| --- | --- |
| keySelector | Bir elemandan anahtar çıkarmak için bir fonksiyon. |

### ReturnValue

Anahtarın azalan sırasına göre sıralanmış elemanları içeren bir IOrderedEnumerable.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IOrderedEnumerable](../../../system.linq/iorderedenumerable/)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
