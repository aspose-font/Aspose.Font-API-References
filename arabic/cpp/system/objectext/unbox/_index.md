---
title: "طريقة System::ObjectExt::Unbox"
linktitle: "فك الصندوق"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::ObjectExt::Unbox. يفك قيم السلسلة في C++."
type: docs
weight: 1600
url: /ar/cpp/system/objectext/unbox/
---
## ObjectExt::Unbox(const SmartPtr\<Object\>\&) method


يفك تغليف قيم السلسلة.

```cpp
String System::ObjectExt::Unbox(const SmartPtr<Object> &obj)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) لفك |

### ReturnValue

[String](../../string/) representation of boxed string, can be null if boxed string was null.

## انظر أيضًا

* Class [String](../../string/)
* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(const SmartPtr\<Object\>\&) method


يفك أنواع القيم بعد تحويلها إلى [Object](../../object/). تنفيذ للأنواع غير المتعداد وغير القابلة للفراغ.

```cpp
template<class T> static std::enable_if<!std::is_enum<T>::value &&!detail::has_operator_equal<T>::value, T>::type System::ObjectExt::Unbox(const SmartPtr<Object> &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيمة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) للفك. |

### ReturnValue

القيمة المفكوكة.

## انظر أيضًا

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(const SmartPtr\<Object\>\&) method


يفك أنواع القيم بعد تحويلها إلى [Object](../../object/). تنفيذ للأنواع غير المتعداد وغير القابلة للفراغ.

```cpp
template<class T> static std::enable_if<!std::is_enum<T>::value &&detail::has_operator_equal<T>::value, T>::type System::ObjectExt::Unbox(const SmartPtr<Object> &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيمة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) للفك. |

### ReturnValue

القيمة المفكوكة.

## انظر أيضًا

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(const SmartPtr\<Object\>\&) method


يفك أنواع القيم بعد تحويلها إلى [Object](../../object/). تنفيذ لأنواع التعداد.

```cpp
template<typename T> static std::enable_if<std::is_enum<T>::value, T>::type System::ObjectExt::Unbox(const SmartPtr<Object> &obj)
```


| معامل | الوصف |
| --- | --- |
| T | نوع [Enum](../../enum/). |

| معامل | نوع | الوصف |
| --- | --- | --- |
| obj | const SmartPtr\<Object\>\& | [Object](../../object/) للفك. |

### ReturnValue

[Enum](../../enum/) value.

## انظر أيضًا

* Class [SmartPtr](../../smartptr/)
* Class [Object](../../object/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(E) method


يقوم بتحويل أنواع التعداد.

```cpp
template<class T,class E> static std::enable_if<std::is_enum<E>::value &&std::is_enum<T>::value, T>::type System::ObjectExt::Unbox(E e)
```


| معامل | الوصف |
| --- | --- |
| T | نوع تعداد الوجهة. |
| ه | نوع تعداد المصدر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| e | ه | القيمة التي يجب فكها. |

### ReturnValue

قيمة التعداد المحوّلة.

## انظر أيضًا

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Unbox(E) method


يفك تغليف أنواع التعداد إلى عدد صحيح.

```cpp
template<class T,class E> static std::enable_if<std::is_enum<E>::value &&std::numeric_limits<T>::is_integer, T>::type System::ObjectExt::Unbox(E e)
```


| معامل | الوصف |
| --- | --- |
| T | نوع العدد الصحيح الوجهة. |
| ه | نوع تعداد المصدر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| e | ه | القيمة التي يجب فكها. |

### ReturnValue

تمثيل عدد صحيح للتعداد.

## انظر أيضًا

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
