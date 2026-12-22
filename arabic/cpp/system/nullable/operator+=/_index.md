---
title: "System::Nullable::operator+= طريقة"
linktitle: "operator+="
second_title: "Aspose.Font لـ C++"
description: "System::Nullable::operator+= طريقة. يطبق operator+=() على القيمة التي يمثلها الكائن الحالي باستخدام القيمة التي يمثلها كائن Nullable المحدد كمعامل جانبي أيمن في C++."
type: docs
weight: 1300
url: /ar/cpp/system/nullable/operator+=/
---
## Nullable::operator+=(const Nullable\<T1\>\&) method


يطبق [operator+=()](./) على القيمة التي يمثلها الكائن الحالي باستخدام القيمة التي يمثلها كائن [Nullable](../) المحدد كمعامل جانبي أيمن.

```cpp
template<typename T1> Nullable<T> System::Nullable<T>::operator+=(const Nullable<T1> &other)
```


| معامل | الوصف |
| --- | --- |
| T1 | النوع الأساسي لكائن [Nullable](../) الذي تُستخدم قيمته الممثلة كمعامل جانبي أيمن لـ [operator+=()](./) |

| معامل | نوع | الوصف |
| --- | --- | --- |
| other | const Nullable\<T1\>\& | مرجع ثابت إلى كائن [Nullable](../) تُستخدم قيمته الممثلة كمعامل جانبي أيمن للـ [operator+=()](./) المطبق على القيمة التي يمثلها الكائن الحالي. |

### ReturnValue

مرجع إلى الذات

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator+=(const T1\&) method


يطبق [operator+=()](./) على القيمة التي يمثلها الكائن الحالي باستخدام القيمة المحددة كمعامل جانبي أيمن.

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value, Nullable<T>>::type System::Nullable<T>::operator+=(const T1 &other)
```


| معامل | الوصف |
| --- | --- |
| T1 | نوع القيمة المستخدمة كقيمة جانبية أيمن لـ [operator+=()](./) |

| معامل | نوع | الوصف |
| --- | --- | --- |
| other | const T1\& | مرجع ثابت إلى القيمة المستخدمة كقيمة جانبية أيمن للـ [operator+=()](./) المطبق على القيمة التي يمثلها الكائن الحالي. |

### ReturnValue

مرجع إلى الذات

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator+=(std::nullptr_t) method


يعيد ضبط الكائن الحالي بحيث يمثل قيمة null.

```cpp
Nullable<T> System::Nullable<T>::operator+=(std::nullptr_t)
```


### ReturnValue

نسخة من الذات

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
