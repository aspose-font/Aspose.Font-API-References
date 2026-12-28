---
title: "System::Array::Exists metodu"
linktitle: "Exists"
second_title: "Aspose.Font C++ için"
description: "System::Array::Exists metodu. Belirtilen Array nesnesinin, belirtilen koşul (predicate) gereksinimlerini karşılayan bir öğe içerip içermediğini C++'ta belirler."
type: docs
weight: 5200
url: /tr/cpp/system/array/exists/
---
## Array::Exists method


Belirtilen [Array](../) nesnesinin, belirtilen koşul (predicate) gereksinimlerini karşılayan bir öğe içerip içermediğini belirler.

```cpp
static bool System::Array<T>::Exists(ArrayPtr<T> arr, std::function<bool(T)> match)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arr | ArrayPtr\<T\> | Öğenin aranacağı dizi |
| eşleşme | std::function\<bool(T)> | Gereksinimleri tanımlayan ve bir öğenin bunları karşılayıp karşılamadığını kontrol eden fonksiyon nesnesi |

### ReturnValue

Eğer **arr** tanımlanan **match** gereksinimlerini karşılayan bir öğe içeriyorsa doğru

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
