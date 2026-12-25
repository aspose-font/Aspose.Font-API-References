---
title: "System::DynamicWeakPtr::Reference فئة"
linktitle: "Reference"
second_title: "Aspose.Font لـ C++"
description: "System::DynamicWeakPtr::Reference فئة. فئة مرجعية تضمن استدعاء DynamicWeakPtr::Apply. تُستخدم إذا تم تمرير DynamicWeakPtr كمعامل مرجع SmartPtr إلى دالة قد تقوم بتعيينه في C++."
type: docs
weight: 700
url: /ar/cpp/system/dynamicweakptr/reference/
---
## Reference class


[Reference](./) class which ensures that DynamicWeakPtr::Apply is called. Used if [DynamicWeakPtr](../) is passed as [SmartPtr](../../smartptr/) reference parameter to function which may assign to it.

```cpp
class Reference
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [operator DynamicWeakPtr_ &](./operatordynamicweakptr_&/)() const | عامل التحويل. يسمح باستخدام [Reference](./) في السياقات التي يلزم فيها [DynamicWeakPtr_](../dynamicweakptr_/). |
| [Reference](./reference/)(DynamicWeakPtr_\&) | ينشئ مرجعًا لمؤشر ذكي. |
| [Reference](./reference/)(Reference\&&) | يبني مرجع مؤشر ذكي بنقل. |
| [~Reference](./~reference/)() | يدمر المرجع. يضمن استدعاء Apply() على المؤشر الذكي المشار إليه. |
## انظر أيضًا

* Class [DynamicWeakPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
