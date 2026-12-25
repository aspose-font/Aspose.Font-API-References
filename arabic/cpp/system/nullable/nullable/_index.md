---
title: "منشئ System::Nullable::Nullable"
linktitle: "قابل للفراغ"
second_title: "Aspose.Font لـ C++"
description: "منشئ System::Nullable::Nullable. ينشئ مثيلاً يمثل قيمة null في C++."
type: docs
weight: 100
url: /ar/cpp/system/nullable/nullable/
---
## Nullable::Nullable() constructor


ينشئ مثيلًا يمثل قيمة فارغة.

```cpp
System::Nullable<T>::Nullable()
```

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::Nullable(const Nullable\<T1\>\&) constructor


ينشئ مثيلاً يمثل قيمة يتم تمثيلها بواسطة الكائن [Nullable](../) المحدد. قد يمثل الكائن nullable المحدد قيمة من نوع مختلف عن النوع الأساسي للمثيل المنشأ، وفي هذه الحالة يتم تحويل القيمة الممثلة إلى قيمة من النوع T.

```cpp
template<typename T1> System::Nullable<T>::Nullable(const Nullable<T1> &value)
```


| معامل | الوصف |
| --- | --- |
| T1 | نوع القيمة التي يمثلها الكائن [Nullable](../) المحدد |

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::Nullable(const T1\&) constructor


ينشئ مثيلاً من فئة [Nullable](../) يمثل القيمة المحددة محوّلة (إذا لزم الأمر) إلى قيمة النوع الأساسي T.

```cpp
template<typename T1> System::Nullable<T>::Nullable(const T1 &value)
```


| معامل | الوصف |
| --- | --- |
| T1 | نوع القيمة المحددة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const T1\& | إشارة ثابتة إلى القيمة التي سيُمثَّلها الكائن [Nullable](../) الذي تم إنشاؤه حديثًا |

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Nullable::Nullable(std::nullptr_t) constructor


ينشئ مثيلًا يمثل null.

```cpp
System::Nullable<T>::Nullable(std::nullptr_t)
```

## انظر أيضًا

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
