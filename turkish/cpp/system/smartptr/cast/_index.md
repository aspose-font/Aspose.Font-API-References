---
title: "System::SmartPtr::Cast yöntemi"
linktitle: "Cast"
second_title: "Aspose.Font C++ için"
description: "System::SmartPtr::Cast yöntemi. C++'da işaretçiyi türetilmiş tipe dynamic_cast ile dönüştürür."
type: docs
weight: 400
url: /tr/cpp/system/smartptr/cast/
---
## SmartPtr::Cast() const method


İşaretçiyi dynamic_cast kullanarak türetilmiş tipe dönüştürür.

```cpp
template<class Y,typename Check> std::enable_if_t<!Check::value &&!std::is_same<Y, T>::value &&!std::is_base_of<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| Parametre | Açıklama |
| --- | --- |
| Y | İşaret edilen nesnenin hedef tipi. |
| Kontrol | Dönüştürme mevcut değilse istisna fırlatmak için bayraklar. |

### ReturnValue

Her zaman paylaşımlı modda olan değiştirilmiş tipte işaretçi. Dönüştürme mevcut değilse nullptr döndürür.

## Ayrıca Bakınız

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::Cast() const method


İşaretçiyi dynamic_cast kullanarak türetilmiş tipe dönüştürür.

```cpp
template<class Y,typename Check> std::enable_if_t<Check::value &&!std::is_same<Y, T>::value &&!std::is_base_of<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| Parametre | Açıklama |
| --- | --- |
| Y | İşaret edilen nesnenin hedef tipi. |
| Kontrol | Dönüştürme mevcut değilse istisna fırlatmak için bayraklar. |

### ReturnValue

Her zaman paylaşımlı modda olan değiştirilmiş tipte işaretçi. Dönüştürme mevcut değilse InvalidCastException fırlatır.

## Ayrıca Bakınız

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::Cast() const method


İşaretçiyi static_cast kullanarak temel tipe dönüştürür.

```cpp
template<class Y,typename Check> std::enable_if_t<!std::is_same<Y, T>::value &&std::is_base_of<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| Parametre | Açıklama |
| --- | --- |
| Y | İşaret edilen nesnenin hedef tipi. |
| Kontrol | Dönüştürme mevcut değilse istisna fırlatmak için bayraklar. |

### ReturnValue

Her zaman paylaşımlı modda olan, değiştirilmiş tipteki işaretçi.

## Ayrıca Bakınız

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::Cast() const method


İşaretçiyi kendi tipine dönüştürür.

```cpp
template<class Y,typename Check> std::enable_if_t<std::is_same<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| Parametre | Açıklama |
| --- | --- |
| Y | İşaret edilen nesnenin hedef tipi. |
| Kontrol | Dönüştürme mevcut değilse istisna fırlatmak için bayraklar. |

### ReturnValue

Her zaman paylaşımlı modda olan, değiştirilmiş tipteki işaretçi.

## Ayrıca Bakınız

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
