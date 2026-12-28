---
title: "System::Collections::Generic::IEnumerable::LINQ_FirstOrDefault yöntemi"
linktitle: "LINQ_FirstOrDefault"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::IEnumerable::LINQ_FirstOrDefault yöntemi. C++'da bir dizinin ilk elemanını döndürür; dizi boşsa varsayılan bir değer döndürür."
type: docs
weight: 1800
url: /tr/cpp/system.collections.generic/ienumerable/linq_firstordefault/
---
## IEnumerable::LINQ_FirstOrDefault() method


Bir dizinin ilk öğesini döndürür; dizi boşsa varsayılan bir değer döndürür.

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_FirstOrDefault()
```


### ReturnValue

Dizinin ilk elemanı veya dizi boşsa varsayılan oluşturulmuş değer.

## Ayrıca Bakınız

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_FirstOrDefault(std::function\<bool(T)>) method


Koşulu sağlayan dizinin ilk öğesini döndürür; böyle bir öğe bulunamazsa varsayılan bir değer döndürür.

```cpp
T System::Collections::Generic::IEnumerable<T>::LINQ_FirstOrDefault(std::function<bool(T)> predicate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| predicate | std::function\<bool(T)> | Her elemanı bir koşul için test eden bir fonksiyon. |

### ReturnValue

Kaynak boşsa veya hiçbir eleman predicate tarafından belirtilen testi geçmezse default(T); aksi takdirde, predicate tarafından belirtilen testi geçen ilk eleman.

## Ayrıca Bakınız

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
