---
title: "System::Array::TrueForAll method"
linktitle: "TrueForAll"
second_title: "Aspose.Font C++ için"
description: "System::Array::TrueForAll yöntemi. Belirtilen C++ dizisindeki tüm öğelerin, belirtilen koşulu sağlayıp sağlamadığını belirler."
type: docs
weight: 6100
url: /tr/cpp/system/array/trueforall/
---
## Array::TrueForAll method


Belirtilen dizideki tüm öğelerin, belirtilen koşul tarafından tanımlanan koşulları karşılayıp karşılamadığını belirler.

```cpp
static bool System::Array<T>::TrueForAll(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | [Array](../) koşullara karşı eşleşecek öğeler |
| eşleşme | System::Predicate\<T\> | Dizi öğelerini eşleştirmek için koşulları tanımlayan bir koşul fonksiyonu |

### ReturnValue

tüm arr dizisi öğeleri predicate match tarafından tanımlanan koşulları sağlarsa true, aksi takdirde false

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
