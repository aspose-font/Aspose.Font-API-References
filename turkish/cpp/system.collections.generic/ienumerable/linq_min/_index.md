---
title: "System::Collections::Generic::IEnumerable::LINQ_Min yöntemi."
linktitle: "LINQ_Min"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::IEnumerable::LINQ_Min yöntemi. Dizinin en küçük elemanını C++'da döndürür."
type: docs
weight: 2300
url: /tr/cpp/system.collections.generic/ienumerable/linq_min/
---
## IEnumerable::LINQ_Min() method


Dizinin en küçük öğesini döndürür.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Min()
```


### ReturnValue

Dizideki en küçük değer.

## Ayrıca Bakınız

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Min(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Min(const Func<Source, ResultType> &selector)
```

## Ayrıca Bakınız

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Min(const Func\<T, ResultType\>\&) method


Genel bir dizideki her öğeye bir dönüşüm işlevi uygular ve elde edilen en küçük değeri döndürür.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Min(const Func<T, ResultType> &selector)
```


| Parametre | Açıklama |
| --- | --- |
| ResultType | Seçici tarafından döndürülen değerin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | Her öğeye uygulanacak bir dönüşüm işlevi. |

### ReturnValue

Dizideki minimum değer.

## Ayrıca Bakınız

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
