---
title: "طريقة System::ObjectExt::Coalesce"
linktitle: "Coalesce"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::ObjectExt::Coalesce. تنفيذ ترجمة العامل ''??'' للأنواع القابلة للإلغاء في C++."
type: docs
weight: 500
url: /ar/cpp/system/objectext/coalesce/
---
## ObjectExt::Coalesce(System::Nullable\<T0\>, T1) method


تنفيذ ترجمة المشغل '??' للأنواع القابلة للـ null.

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::Coalesce(System::Nullable<T0> value, T1 func)
```


| معامل | الوصف |
| --- | --- |
| T0 | نوع قيمة الجانب الأيسر. |
| T1 | نوع الدالة اللامبادية التي تغلف تعبير الجانب الأيمن. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | System::Nullable\<T0\> | قيمة الجانب الأيسر. |
| func | T1 | تعبير الجانب الأيمن. |

### ReturnValue

إذا كانت قيمة LHS غير فارغة، تُرجع LHS، وإلا تحسب تعبير RHS وتُرجع النتيجة.

## انظر أيضًا

* Class [Nullable](../../nullable/)
* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ObjectExt::Coalesce(T0, T1) method


تنفيذ ترجمة المشغل '??' للأنواع غير القابلة للـ null.

```cpp
template<typename T0,typename T1> static auto System::ObjectExt::Coalesce(T0 value, T1 func)
```


| معامل | الوصف |
| --- | --- |
| T0 | نوع قيمة الجانب الأيسر. |
| T1 | نوع الدالة اللامبادية التي تغلف تعبير الجانب الأيمن. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | T0 | قيمة الجانب الأيسر. |
| func | T1 | تعبير الجانب الأيمن. |

### ReturnValue

إذا كانت قيمة LHS غير فارغة، تُرجع LHS، وإلا تحسب تعبير RHS وتُرجع النتيجة.

## انظر أيضًا

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
