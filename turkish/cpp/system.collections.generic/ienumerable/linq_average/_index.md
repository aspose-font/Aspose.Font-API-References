---
title: "System::Collections::Generic::IEnumerable::LINQ_Average metodu"
linktitle: "LINQ_Average"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::IEnumerable::LINQ_Average metodu. C++'ta sayısal değerler dizisinin ortalamasını hesaplar."
type: docs
weight: 900
url: /tr/cpp/system.collections.generic/ienumerable/linq_average/
---
## IEnumerable::LINQ_Average() method


Sayısal değerlerden oluşan bir dizinin ortalamasını hesaplar.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Average()
```


### ReturnValue

Dizideki değerlerin ortalaması.

## Ayrıca Bakınız

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<Source, ResultType> &selector)
```

## Ayrıca Bakınız

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Average(const Func\<T, ResultType\>\&) method


Girdi dizisinin her elemanına bir dönüşüm fonksiyonu uygulayarak elde edilen değerlerden oluşan bir dizinin ortalamasını hesaplar.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Average(const Func<T, ResultType> &selector)
```


| Parametre | Açıklama |
| --- | --- |
| ResultType | Seçici tarafından döndürülen değerin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | Her öğeye uygulanacak bir dönüşüm işlevi. |

### ReturnValue

Projeksiyon değerlerinin ortalaması.

## Ayrıca Bakınız

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
