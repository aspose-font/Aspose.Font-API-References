---
title: "System::Nullable::operator&= yöntemi"
linktitle: "operator&="
second_title: "Aspose.Font C++ için"
description: "System::Nullable::operator&= yöntemi. C++'da belirtilen değeri sağ taraf argümanı olarak kullanarak mevcut nesne tarafından temsil edilen değere operator&=() uygular."
type: docs
weight: 1100
url: /tr/cpp/system/nullable/operator&=/
---
## Nullable::operator&= method


[operator&=()](./) öğesini, belirtilen değeri sağ taraf argümanı olarak kullanarak mevcut nesne tarafından temsil edilen değere uygular.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, bool>::value, Nullable<T>>::type System::Nullable<T>::operator&=(bool other)
```


| Parametre | Açıklama |
| --- | --- |
| T1 | SFINAE'nin çalışması için şablon parametresi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| other | bool | Mevcut nesne tarafından temsil edilen değere uygulanan [operator&=()](./) işleminin sağ taraf değeri olarak kullanılan bir boolean değer. |

### ReturnValue

Kendisine bir referans.

## Ayrıca Bakınız

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
