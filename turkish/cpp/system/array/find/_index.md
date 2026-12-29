---
title: "System::Array::Find metodu"
linktitle: "Bul"
second_title: "Aspose.Font C++ için"
description: "System::Array::Find metodu. Belirtilen dizide, belirtilen koşul fonksiyonunu karşılayan ilk öğeyi C++'ta arar."
type: docs
weight: 5300
url: /tr/cpp/system/array/find/
---
## Array::Find method


Belirtilen dizide, belirtilen koşulun şartlarını sağlayan ilk öğeyi arar.

```cpp
static T System::Array<T>::Find(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | [Array](../) bir öğeyi aramak için |
| eşleşme | System::Predicate\<T\> | Dizi öğelerini eşleştirmek için koşulları tanımlayan bir koşul fonksiyonu |

### ReturnValue

Koşul fonksiyonu tarafından tanımlanan koşulları karşılayan dizideki ilk öğenin kopyası, aksi takdirde T tipinin varsayılan değeri

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
