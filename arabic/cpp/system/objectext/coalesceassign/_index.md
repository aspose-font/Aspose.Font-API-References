---
title: "System::ObjectExt::CoalesceAssign طريقة"
linktitle: "CoalesceAssign"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::ObjectExt::CoalesceAssign. تنفيذ ترجمة العامل ''??='' في C++."
type: docs
weight: 600
url: /ar/cpp/system/objectext/coalesceassign/
---
## ObjectExt::CoalesceAssign method


تنفيذ ترجمة عامل '??='.

```cpp
template<typename T0,typename T1> static T0 & System::ObjectExt::CoalesceAssign(T0 &value, T1 func)
```


| معامل | الوصف |
| --- | --- |
| T0 | نوع قيمة الجانب الأيسر. |
| T1 | نوع الدالة اللامبادية التي تغلف تعبير الجانب الأيمن. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | T0\& | قيمة الجانب الأيسر. |
| func | T1 | تعبير الجانب الأيمن. |

### ReturnValue

إذا كانت قيمة LHS غير فارغة، تُرجع LHS، وإلا تحسب تعبير RHS وتُرجع النتيجة.

## انظر أيضًا

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
