---
title: "System::Text::Json::Serialization::Metadata::UnboxRef yöntemi"
linktitle: "UnboxRef"
second_title: "Aspose.Font C++ için"
description: "System::Text::Json::Serialization::Metadata::UnboxRef yöntemi. Kutulanmış bir değer tipini, kutulanmış değerin yerinde değiştirilmesine izin veren değiştirilebilir bir referansa çözer. Yalnızca C++'da Object'ten türetilmemiş değer tipleri için BoxedValue<T> sarmalayıcılarını destekler."
type: docs
weight: 2400
url: /tr/cpp/system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Kutulanmış bir değer tipini, kutulanmış değerin yerinde değiştirilmesine izin veren değiştirilebilir bir referansa çözer. Yalnızca [Object](../../system/object/)'ten türetilmemiş değer tipleri için [BoxedValue<T>](../../system/boxedvalue/) sarmalayıcılarını destekler.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | [Object](../../system/object/)'ten türetilmemiş değer tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | Çözülmek üzere [Object](../../system/object/). |

### ReturnValue

Depolanan değere değiştirilebilir referans.

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>\&) method


Kutulanmış bir değer tipini, kutulanmış değerin yerinde değiştirilmesine izin veren değiştirilebilir bir referansa çözer. Hem [BoxedValue<T>](../../system/boxedvalue/) sarmalayıcılarını hem de ham T örneklerini destekler.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | [Object](../../system/object/)'ten türetilmiş değer tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | Çözülmek üzere [Object](../../system/object/). |

### ReturnValue

Depolanan değere değiştirilebilir referans.

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
