---
title: "System::Collections::Generic::IEnumerable::LINQ_GroupBy yöntemi"
linktitle: "LINQ_GroupBy"
second_title: "Aspose.Font C++ için"
description: "C++'da System::Collections::Generic::IEnumerable sınıfının LINQ_GroupBy yöntemini nasıl kullanılır."
type: docs
weight: 1900
url: /tr/cpp/system.collections.generic/ienumerable/linq_groupby/
---
## IEnumerable::LINQ_GroupBy(System::Func\<Source, Key\>) method




```cpp
template<typename Key> SharedPtr<IEnumerable<SharedPtr<System::Linq::IGrouping<Key, Source>>>> System::Collections::Generic::IEnumerable<T>::LINQ_GroupBy(System::Func<Source, Key> keyPredicate)
```

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [IGrouping](../../../system.linq/igrouping/)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_GroupBy(System::Func\<Source, Key\>, System::Func\<Source, Element\>) method




```cpp
template<typename Key,typename Element> SharedPtr<IEnumerable<SharedPtr<System::Linq::IGrouping<Key, Element>>>> System::Collections::Generic::IEnumerable<T>::LINQ_GroupBy(System::Func<Source, Key> keyPredicate, System::Func<Source, Element> elementSelector)
```

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [IGrouping](../../../system.linq/igrouping/)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_GroupBy(System::Func\<T, Key\>) method


Bir dizinin öğelerini gruplar.

```cpp
template<typename Key> System::SharedPtr<IEnumerable<System::SharedPtr<System::Linq::IGrouping<Key, T>>>> System::Collections::Generic::IEnumerable<T>::LINQ_GroupBy(System::Func<T, Key> keyPredicate)
```


| Parametre | Açıklama |
| --- | --- |
| Key | keyPredicate tarafından döndürülen anahtarın tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| keyPredicate | System::Func\<T, Key\> | Her eleman için anahtarı çıkartan bir fonksiyon. |

### ReturnValue

Bir [IEnumerable](../) nesnesi, nesneler dizisi ve bir anahtar içerir

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [IGrouping](../../../system.linq/igrouping/)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_GroupBy(System::Func\<T, Key\>, System::Func\<T, Element\>) method


Bir dizinin öğelerini gruplar.

```cpp
template<typename Key,typename Element> System::SharedPtr<IEnumerable<System::SharedPtr<System::Linq::IGrouping<Key, Element>>>> System::Collections::Generic::IEnumerable<T>::LINQ_GroupBy(System::Func<T, Key> keyPredicate, System::Func<T, Element> elementSelector)
```


| Parametre | Açıklama |
| --- | --- |
| Key | keyPredicate tarafından döndürülen anahtarın tipi |
| Öğe | elementSelector tarafından döndürülen elemanın tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| keyPredicate | System::Func\<T, Key\> | Her eleman için anahtarı çıkartan bir fonksiyon. |
| elementSelector | System::Func\<T, Element\> | Her eleman için değer anahtarını çıkartan bir fonksiyon. |

### ReturnValue

Bir [IEnumerable](../) nesnesi, nesneler dizisi ve bir anahtar içerir

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [IGrouping](../../../system.linq/igrouping/)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
