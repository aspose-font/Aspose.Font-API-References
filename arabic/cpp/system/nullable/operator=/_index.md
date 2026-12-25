---
title: "System::Nullable::operator= طريقة"
linktitle: "operator="
second_title: "Aspose.Font لـ C++"
description: "System::Nullable::operator= method. يستبدل القيمة الحالية الممثلة للعنصر بالقيمة المحددة في C++."
type: docs
weight: 1800
url: /ar/cpp/system/nullable/operator=/
---
## Nullable::operator=(const Nullable\<T1\>\&) method


يستبدل القيمة التي يمثلها الكائن حالياً بالقيمة المحددة.

```cpp
template<typename T1> Nullable<T> & System::Nullable<T>::operator=(const Nullable<T1> &x)
```


| معامل | الوصف |
| --- | --- |
| ال | نوع القيمة الجديدة التي سيتم تمثيلها بواسطة الكائن الحالي |

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | const Nullable\<T1\>\& | القيمة الجديدة التي سيتم تمثيلها بواسطة الكائن الحالي |

### ReturnValue

مرجع إلى الذات

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator=(const T1\&) method


يستبدل القيمة التي يمثلها الكائن حالياً بالقيمة المحددة.

```cpp
template<typename T1> std::enable_if<!IsNullable<T1>::value &&!std::is_null_pointer<T1>::value, Nullable<T> &>::type System::Nullable<T>::operator=(const T1 &x)
```


| معامل | الوصف |
| --- | --- |
| ال | نوع القيمة الجديدة التي سيتم تمثيلها بواسطة الكائن الحالي |

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | const T1\& | القيمة الجديدة التي سيتم تمثيلها بواسطة الكائن الحالي |

### ReturnValue

مرجع إلى الذات

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::operator=(std::nullptr_t) method


يعين قيمة null للكائن الحالي.

```cpp
template<typename T1,typename> Nullable<T> System::Nullable<T>::operator=(std::nullptr_t)
```


### ReturnValue

كائن [Nullable](../) يمثل قيمة فارغة.

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
