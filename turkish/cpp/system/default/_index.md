---
title: "System::Default yöntemi"
linktitle: "Varsayılan"
second_title: "Aspose.Font C++ için"
description: "System::Default yöntemi. C++'da istisna olmayan tipin tek varsayılan-oluşturulmuş örneğine referansı döndürür."
type: docs
weight: 17800
url: /tr/cpp/system/default/
---
## System::Default() method


İstisna olmayan tipin tek varsayılan oluşturulmuş örneğine referansı döndürür.

```cpp
template<typename T> std::enable_if<!IsExceptionWrapper<T>::value, constT &>::type System::Default()
```


| Parametre | Açıklama |
| --- | --- |
| T | Örneği döndürülen tip |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Default() method


İstisna tipinin tek varsayılan oluşturulmuş örneğine referansı döndürür.

```cpp
template<typename T> std::enable_if<IsExceptionWrapper<T>::value, constT &>::type System::Default()
```


| Parametre | Açıklama |
| --- | --- |
| T | Örneği döndürülen tip |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
