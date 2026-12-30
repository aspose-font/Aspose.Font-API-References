---
title: "System::Array::FindAll metodu"
linktitle: "FindAll"
second_title: "Aspose.Font C++ için"
description: "System::Array::FindAll metodu. Belirtilen koşul (predicate) tarafından tanımlanan koşullara uyan tüm öğeleri C++'ta getirir."
type: docs
weight: 5400
url: /tr/cpp/system/array/findall/
---
## Array::FindAll method


Belirtilen koşul tarafından tanımlanan şartları karşılayan tüm öğeleri alır.

```cpp
static System::ArrayPtr<T> System::Array<T>::FindAll(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | [Array](../) içinde öğeleri aramak için |
| eşleşme | System::Predicate\<T\> | Dizi öğelerini eşleştirmek için koşulları tanımlayan bir koşul fonksiyonu |

### ReturnValue

Belirtilen koşul (predicate) tarafından tanımlanan koşullara uyan tüm öğeleri içeren bir [Array](../), eğer bulunursa; aksi takdirde boş bir [Array](../).

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
