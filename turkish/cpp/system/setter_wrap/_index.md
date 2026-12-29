---
title: "System::setter_wrap yöntemi"
linktitle: "setter_wrap"
second_title: "Aspose.Font C++ için"
description: "System::setter_wrap yöntemi. C++'ta tip dönüşümüyle örnek setter fonksiyonları için aşırı yükleme."
type: docs
weight: 40300
url: /tr/cpp/system/setter_wrap/
---
## System::setter_wrap(Host *const, void(HostSet::*)(T2), T) method


Tip dönüşümüyle örnek setter fonksiyonları için aşırı yükleme.

```cpp
template<typename T,typename T2,typename Host,typename HostSet> std::enable_if<std::is_base_of<HostSet, Host>::value, T>::type System::setter_wrap(Host *const host, void(HostSet::*pSetter)(T2), T value)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değer tipi. |
| T2 | Setter fonksiyonu tarafından beklenen tip. |
| Host | Örnek tipi. |
| HostSet | - Özelliğin ayarlayıcısının tanımlandığı Host kendisi veya onun temel türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| host | Host *const | [Object](../object/) ayarlayıcı fonksiyonunu çağırmak için. |
| pSetter | void(HostSet::*)(T2) | Ayarlayıcı fonksiyon referansı. |
| value | T | Ayarlanacak değer. |

### ReturnValue

değeri ayarla.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::setter_wrap(void(*)(T2), T) method


Tür dönüşümüyle statik ayarlayıcı fonksiyonlar için aşırı yükleme.

```cpp
template<typename T,typename T2> T System::setter_wrap(void(*pSetter)(T2), T value)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değer tipi. |
| T2 | Setter fonksiyonu tarafından beklenen tip. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| pSetter | void(*)(T2) | Statik ayarlayıcı fonksiyon referansı. |
| value | T | Ayarlanacak değer. |

### ReturnValue

değeri ayarla.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
