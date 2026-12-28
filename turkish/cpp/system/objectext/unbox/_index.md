---
title: "System::ObjectExt::Unbox yöntemi"
linktitle: "Unbox"
second_title: "Aspose.Font C++ için"
description: "System::ObjectExt::Unbox yöntemi. C++'ta dize değerlerini unbox eder."
type: docs
weight: 1600
url: /tr/cpp/system/objectext/unbox/
---
## ObjectExt::Unbox(const SmartPtr\<Object\>\&) method


Dize değerlerini kutudan çıkarır.

```cpp
String System::ObjectExt::Unbox(const SmartPtr<Object> &obj)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) unbox etmek için. |

### ReturnValue

[String](../../string/) representation of boxed string, can be null if boxed string was null.

## Ayrıca Bakınız

* Class [String](../../string/)
* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(const SmartPtr\<Object\>\&) method


Değer tiplerini [Object](../../object/)'a dönüştürdükten sonra unbox eder. Enum olmayan ve non-nullable tipler için uygulama.

```cpp
template<class T> static std::enable_if<!std::is_enum<T>::value &&!detail::has_operator_equal<T>::value, T>::type System::ObjectExt::Unbox(const SmartPtr<Object> &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değer tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) unbox etmek için. |

### ReturnValue

Unbox edilmiş değer.

## Ayrıca Bakınız

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(const SmartPtr\<Object\>\&) method


Değer tiplerini [Object](../../object/)'a dönüştürdükten sonra unbox eder. Enum olmayan ve non-nullable tipler için uygulama.

```cpp
template<class T> static std::enable_if<!std::is_enum<T>::value &&detail::has_operator_equal<T>::value, T>::type System::ObjectExt::Unbox(const SmartPtr<Object> &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | Değer tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) unbox etmek için. |

### ReturnValue

Unbox edilmiş değer.

## Ayrıca Bakınız

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(const SmartPtr\<Object\>\&) method


Değer tiplerini [Object](../../object/)'a dönüştürdükten sonra unbox eder. Enum tipleri için uygulama.

```cpp
template<typename T> static std::enable_if<std::is_enum<T>::value, T>::type System::ObjectExt::Unbox(const SmartPtr<Object> &obj)
```


| Parametre | Açıklama |
| --- | --- |
| T | [Enum](../../enum/) türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) unbox etmek için. |

### ReturnValue

[Enum](../../enum/) value.

## Ayrıca Bakınız

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(E) method


Enum tiplerini dönüştürür.

```cpp
template<class T,class E> static std::enable_if<std::is_enum<E>::value &&std::is_enum<T>::value, T>::type System::ObjectExt::Unbox(E e)
```


| Parametre | Açıklama |
| --- | --- |
| T | Hedef enum türü. |
| E | Kaynak enum türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| e | E | Unbox edilecek değer. |

### ReturnValue

Dönüştürülmüş enum değeri.

## Ayrıca Bakınız

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(E) method


Enum tiplerini tam sayıya kutudan çıkarır.

```cpp
template<class T,class E> static std::enable_if<std::is_enum<E>::value &&std::numeric_limits<T>::is_integer, T>::type System::ObjectExt::Unbox(E e)
```


| Parametre | Açıklama |
| --- | --- |
| T | Hedef tam sayı türü. |
| E | Kaynak enum türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| e | E | Unbox edilecek değer. |

### ReturnValue

Enum'un tam sayı temsili.

## Ayrıca Bakınız

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
