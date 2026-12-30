---
title: "System::Collections::Generic::IEnumerable::LINQ_Max metodu"
linktitle: "LINQ_Max"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::IEnumerable::LINQ_Max metodu. C++'ta dizinin en büyük elemanını döndürür."
type: docs
weight: 2200
url: /tr/cpp/system.collections.generic/ienumerable/linq_max/
---
## IEnumerable::LINQ_Max() method


Dizinin en büyük öğesini döndürür.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Max()
```


### ReturnValue

Dizideki en büyük değer.

## Ayrıca Bakınız

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Max(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Max(const Func<Source, ResultType> &selector)
```

## Ayrıca Bakınız

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Max(const Func\<T, ResultType\>\&) method


Genel bir dizideki her öğeye bir dönüşüm işlevi uygular ve elde edilen en büyük değeri döndürür.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Max(const Func<T, ResultType> &selector)
```


| Parametre | Açıklama |
| --- | --- |
| ResultType | Seçici tarafından döndürülen değerin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | Her öğeye uygulanacak bir dönüşüm işlevi. |

### ReturnValue

Dizideki maksimum değer.

## Ayrıca Bakınız

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
