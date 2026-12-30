---
title: "System::MakeObject yöntemi"
linktitle: "NesneOluştur"
second_title: "Aspose.Font C++ için"
description: "System::MakeObject yöntemi. C++'ta nesneyi yığıt üzerinde oluşturur ve ona bir shared pointer döndürür."
type: docs
weight: 26400
url: /tr/cpp/system/makeobject/
---
## System::MakeObject(Args\&&...) method


Nesneyi yığıt üzerinde oluşturur ve ona bir shared pointer döndürür.

```cpp
template<class T,class ...> std::enable_if<IsSmartPtr<T>::value, T>::type System::MakeObject(Args &&... args)
```


| Parametre | Açıklama |
| --- | --- |
| T | Örneklemek için sınıfa ait [SmartPtr](../smartptr/). |
| Argümanlar | Yapıcı argümanlarının tipleri. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| args | Args\&&... | Yapıcı argümanları. |

### ReturnValue

[SmartPtr](../smartptr/) to newly created object, always in shared mode.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeObject(Args\&&...) method


Nesneyi yığıt üzerinde oluşturur ve ona bir shared pointer döndürür.

```cpp
template<class T,class ...> std::enable_if<!IsSmartPtr<T>::value, SmartPtr<T>>::type System::MakeObject(Args &&... args)
```


| Parametre | Açıklama |
| --- | --- |
| T | Örneklemek için sınıf. |
| Argümanlar | Yapıcı argümanlarının tipleri. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| args | Args\&&... | Yapıcı argümanları. |

### ReturnValue

[SmartPtr](../smartptr/) to newly created object, always in shared mode.

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
