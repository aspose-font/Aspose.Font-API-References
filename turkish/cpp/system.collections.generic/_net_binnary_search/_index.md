---
title: "System::Collections::Generic::_net_binnary_search yöntemi"
linktitle: "_net_binnary_search"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::_net_binnary_search yöntemi. Rastgele erişimli konteynerde ikili aramayı uygular. Skaler tipler için özelleştirme. C++'da büyük ve küçük operatörlerini kullanarak öğeleri karşılaştırır."
type: docs
weight: 5400
url: /tr/cpp/system.collections.generic/_net_binnary_search/
---
## System::Collections::Generic::_net_binnary_search(const containterT\<T, Allocator\>\&, int, int, T) method


Rastgele erişimli konteynerde ikili aramayı uygular. Skaler tipler için özelleştirme. Öğeleri büyük ve küçük operatörleriyle karşılaştırır.

```cpp
template<template< typename, typename > class,class T,class Allocator> std::enable_if<std::is_scalar<T>::value, int>::type System::Collections::Generic::_net_binnary_search(const containterT<T, Allocator> &container, int index, int count, T value)
```


| Parametre | Açıklama |
| --- | --- |
| containerT | İki şablon argümanı olan: öğe tipi ve ayırıcı tipi ile STL tarzı konteyner şablon türü. |
| T | Öğe türü. |
| Allocator | Ayırıcı tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| container | const containterT\<T, Allocator\>\& | Arama yapılacak konteyner. |
| indeks | int | Arama aralığının başlangıç indeksi. |
| sayım | int | Arama aralığının uzunluğu. |
| value | T | Aranacak değer. |

### ReturnValue

Bulunursa, sonraki öğenin indeksi; aksi takdirde, aramanın durduğu indeksin tamamlayıcıları.

## Ayrıca Bakınız

* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
## System::Collections::Generic::_net_binnary_search(const containterT\<T, Allocator\>\&, int, int, T) method


Rastgele erişimli kapsayıcıda ikili aramayı uygular. Değer tipleri için özelleştirme. CompareTo metodunu kullanır.

```cpp
template<template< typename, typename > class,class T,class Allocator> std::enable_if<!IsSmartPtr<T>::value &&!std::is_scalar<T>::value, int>::type System::Collections::Generic::_net_binnary_search(const containterT<T, Allocator> &container, int index, int count, T value)
```


| Parametre | Açıklama |
| --- | --- |
| containerT | İki şablon argümanı olan: öğe tipi ve ayırıcı tipi ile STL tarzı konteyner şablon türü. |
| T | Öğe türü. |
| Allocator | Ayırıcı tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| container | const containterT\<T, Allocator\>\& | Arama yapılacak konteyner. |
| indeks | int | Arama aralığının başlangıç indeksi. |
| sayım | int | Arama aralığının uzunluğu. |
| value | T | Aranacak değer. |

### ReturnValue

Bulunursa, sonraki öğenin indeksi; aksi takdirde, aramanın durduğu indeksin tamamlayıcıları.

## Ayrıca Bakınız

* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
## System::Collections::Generic::_net_binnary_search(const containterT\<T, Allocator\>\&, int, int, T) method


Rastgele erişimli kapsayıcıda ikili aramayı uygular. Akıllı işaretçiler için özelleştirme. System::Object::CompareTo metodunu kullanır.

```cpp
template<template< typename, typename > class,class T,class Allocator> std::enable_if<IsSmartPtr<T>::value, int>::type System::Collections::Generic::_net_binnary_search(const containterT<T, Allocator> &container, int index, int count, T value)
```


| Parametre | Açıklama |
| --- | --- |
| containerT | İki şablon argümanı olan: öğe tipi ve ayırıcı tipi ile STL tarzı konteyner şablon türü. |
| T | Öğe türü. |
| Allocator | Ayırıcı tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| container | const containterT\<T, Allocator\>\& | Arama yapılacak konteyner. |
| indeks | int | Arama aralığının başlangıç indeksi. |
| sayım | int | Arama aralığının uzunluğu. |
| value | T | Aranacak değer. |

### ReturnValue

Bulunursa, sonraki öğenin indeksi; aksi takdirde, aramanın durduğu indeksin tamamlayıcıları.

## Ayrıca Bakınız

* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
## System::Collections::Generic::_net_binnary_search(const containterT\<T, Allocator\>\&, int, int, T, const SharedPtr\<System::Collections::Generic::IComparer\<T\>\>\&) method


Rastgele erişimli kapsayıcıda ikili aramayı uygular.

```cpp
template<template< typename, typename > class,class T,class Allocator> int System::Collections::Generic::_net_binnary_search(const containterT<T, Allocator> &container, int index, int count, T value, const SharedPtr<System::Collections::Generic::IComparer<T>> &comparer)
```


| Parametre | Açıklama |
| --- | --- |
| containerT | İki şablon argümanı olan: öğe tipi ve ayırıcı tipi ile STL tarzı konteyner şablon türü. |
| T | Öğe türü. |
| Allocator | Ayırıcı tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| container | const containterT\<T, Allocator\>\& | Arama yapılacak konteyner. |
| indeks | int | Arama aralığının başlangıç indeksi. |
| sayım | int | Arama aralığının uzunluğu. |
| value | T | Aranacak değer. |
| comparer | const SharedPtr\<System::Collections::Generic::IComparer\<T\>\>\& | [Comparer](../comparer/) nesnesi. |

### ReturnValue

Bulunursa, sonraki öğenin indeksi; aksi takdirde, aramanın durduğu indeksin tamamlayıcıları.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../system/sharedptr/)
* Class [IComparer](../icomparer/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
