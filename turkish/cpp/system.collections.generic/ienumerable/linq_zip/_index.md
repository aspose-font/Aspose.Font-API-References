---
title: "System::Collections::Generic::IEnumerable::LINQ_Zip yöntemi"
linktitle: "LINQ_Zip"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::IEnumerable::LINQ_Zip yöntemi. Belirtilen bir işlevi iki dizinin karşılık gelen öğelerine uygular ve C++'da sonuçların bir dizisini üretir."
type: docs
weight: 3900
url: /tr/cpp/system.collections.generic/ienumerable/linq_zip/
---
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) method


Belirtilen fonksiyonu iki dizinin karşılık gelen elemanlarına uygular ve sonuçların bir dizisini üretir.

```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<T, TSecond, TResult> &resultSelector)
```


| Parametre | Açıklama |
| --- | --- |
| TSecond | İkinci giriş dizisinin öğelerinin türü. |
| TResult | Sonuç dizisinin öğelerinin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ikinci | SharedPtr\<IEnumerable\<TSecond\>\> | Birleştirilecek ikinci dizi. |
| resultSelector | const Func\<T, TSecond, TResult\>\& | İki diziden öğeleri nasıl birleştireceğini belirten bir işlev. |

### ReturnValue

İki giriş dizisinin birleştirilmiş öğelerini içeren bir [System::Collections::Generic::IEnumerable](../).

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<TFirst, TSecond, TResult\>\&) method




```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<TFirst, TSecond, TResult> &resultSelector)
```

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
