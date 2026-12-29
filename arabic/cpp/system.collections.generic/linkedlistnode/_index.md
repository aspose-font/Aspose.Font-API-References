---
title: "فئة System::Collections::Generic::LinkedListNode"
linktitle: "LinkedListNode"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::Generic::LinkedListNode. عقدة قائمة مرتبطة. تنفّذ غلافًا حول مكرّر std::list الذي يُغلف في قائمة مرتبطة. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة System::MakeObject(). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. دائمًا غلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 3600
url: /ar/cpp/system.collections.generic/linkedlistnode/
---
## LinkedListNode class


عقدة قائمة مرتبطة. تنفّذ غلافًا حول مكرّر std::list الذي يُغلف في قائمة مرتبطة. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. دائمًا غلف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
template<typename T>class LinkedListNode : public System::Object
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيمة المخزنة. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_List](./get_list/)() const | يحصل على القائمة المحتوية. |
| [get_Next](./get_next/)() const | يحصل على العقدة التالية. |
| [get_Previous](./get_previous/)() const | يحصل على العقدة السابقة. |
| [get_Value](./get_value/)() const | يحصل على القيمة المخزنة. |
| [LinkedListNode](./linkedlistnode/)(const T\&) | منشئ. |
| [set_Value](./set_value/)(const T\&) | يضبط القيمة المخزنة. |

## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
