---
title: "System::ObjectExt::Box yöntemi"
linktitle: "Box"
second_title: "Aspose.Font C++ için"
description: "System::ObjectExt::Box yöntemi. C++'ta string değerleri kutular."
type: docs
weight: 200
url: /tr/cpp/system/objectext/box/
---
## ObjectExt::Box(const String\&) method


Dize değerlerini kutular.

```cpp
SmartPtr<Object> System::ObjectExt::Box(const String &value)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const String\& | Kutulanacak değer. |

### ReturnValue

Kaynak dize null ise, kutulanmış değer ya da null.

## Ayrıca Bakınız

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [String](../../string/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Box(const T\&) method


Kutular, [Nullable](../../nullable/) tiplerini [Object](../../object/) tipine dönüştürmek için.

```cpp
template<typename T> static std::enable_if<IsNullable<T>::value, System::SmartPtr<System::Object>>::type System::ObjectExt::Box(const T &value)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değer tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const T\& | Kutulanacak değer. |

### ReturnValue

Kutulanmış değeri tutan nesneye akıllı işaretçi.

## Ayrıca Bakınız

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Box(const T\&) method


Kutular, değer tiplerini [Object](../../object/) tipine dönüştürmek için. Enum olmayan tipler için uygulama.

```cpp
template<typename T> static std::enable_if<!std::is_enum<T>::value &&!IsNullable<T>::value, System::SmartPtr<System::Object>>::type System::ObjectExt::Box(const T &value)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değer tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const T\& | Kutulanacak değer. |

### ReturnValue

Kutulanmış değeri tutan nesneye akıllı işaretçi.

## Ayrıca Bakınız

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Box(const T\&) method


Kutular, değer tiplerini [Object](../../object/) tipine dönüştürmek için. Enum tipleri için uygulama.

```cpp
template<typename T> static std::enable_if<std::is_enum<T>::value, System::SmartPtr<System::Object>>::type System::ObjectExt::Box(const T &value)
```


| Parametre | Açıklama |
| --- | --- |
| T | [Enum](../../enum/) türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const T\& | Kutulanacak [Enum](../../enum/) değeri. |

### ReturnValue

Kutulanmış değeri tutan nesneye akıllı işaretçi.

## Ayrıca Bakınız

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
