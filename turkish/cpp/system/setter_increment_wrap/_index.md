---
title: "System::setter_increment_wrap yöntemi"
linktitle: "setter_increment_wrap"
second_title: "Aspose.Font C++ için"
description: "System::setter_increment_wrap yöntemi. Çevirmen, setter ve getter tanımlı sınıf'' özelliğini hedef alan C#''s artış ifadelerini C++'ta bu fonksiyonun çağrısına dönüştürür."
type: docs
weight: 39500
url: /tr/cpp/system/setter_increment_wrap/
---
## System::setter_increment_wrap(Host *const, T(HostGet::*)(), void(HostSet::*)(T)) method


Çevirmen, setter ve getter tanımlı sınıf' özelliğini hedef alan C#'s artış ifadelerini bu fonksiyonun çağrısına dönüştürür.

```cpp
template<typename T,typename Host,typename HostGet,typename HostSet> std::enable_if<std::is_base_of<HostGet, Host>::value &&std::is_base_of<HostSet, Host>::value, T>::type System::setter_increment_wrap(Host *const host, T(HostGet::*pGetter)(), void(HostSet::*pSetter)(T))
```


| Parametre | Açıklama |
| --- | --- |
| T | Özelliğin türü |
| Host | - değiştirilecek örneğin sınıfı |
| HostGet | - Özelliğin getter'ının tanımlı olduğu Host kendisi veya onun temel tipi |
| HostSet | - Özelliğin setter'ının tanımlı olduğu Host kendisi veya onun temel tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| host | Host *const | Artırılacak özelliği olan bir nesneye işaretçi |
| pGetter | T(HostGet::*)() | Özelliğin getter metoduna işaret eden fonksiyon işaretçisi |
| pSetter | void(HostSet::*)(T) | Özelliğin setter metoduna işaret eden fonksiyon işaretçisi |

### ReturnValue

Özelliğin artırılmış değeri

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::setter_increment_wrap(T(*)(), void(*)(T)) method


Çevirmen, setter ve getter tanımlı sınıf' özelliğini hedef alan C#'s artış ifadelerini bu fonksiyonun çağrısına dönüştürür.

```cpp
template<typename T> T System::setter_increment_wrap(T(*pGetter)(), void(*pSetter)(T))
```


| Parametre | Açıklama |
| --- | --- |
| T | Özelliğin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pGetter | T(*)() | Özelliğin bağımsız getter işlevine işaret eden fonksiyon işaretçisi |
| pSetter | void(*)(T) | Özelliğin ayarlayıcı serbest fonksiyonuna işaret eden fonksiyon işaretçisi |

### ReturnValue

Özelliğin artırılmış değeri

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
