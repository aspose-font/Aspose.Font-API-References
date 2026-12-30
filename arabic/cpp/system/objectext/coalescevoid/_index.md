---
title: "طريقة System::ObjectExt::CoalesceVoid"
linktitle: "CoalesceVoid"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::ObjectExt::CoalesceVoid. تنفيذ عامل ''??'' في الحالة التي يُعيد فيها الجزء الأيمن void (مثلاً يرمي استثناء) في C++."
type: docs
weight: 800
url: /ar/cpp/system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid method


تنفيذ عامل '??' في الحالة عندما يُعيد الجزء الأيمن void (مثلاً يرمي استثناءً).

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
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

ينفّذ func عندما تكون القيمة nullptr ويعيد القيمة.

## انظر أيضًا

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
