---
title: "فئة System::Collections::Generic::IEqualityComparer"
linktitle: "IEqualityComparer"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::Generic::IEqualityComparer. واجهة توفر وسيلة لمقارنة كائنين للتساوي. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة System::MakeObject(). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. دائمًا غلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2500
url: /ar/cpp/system.collections.generic/iequalitycomparer/
---
## IEqualityComparer class


واجهة توفر وسيلة لمقارنة كائنين للتساوي. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. دائمًا غلف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
template<typename T>class IEqualityComparer : public virtual System::Object
```


| معامل | الوصف |
| --- | --- |
| T | النوع الذي يتم مقارنته. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Equals](./equals/)(T, T) const | معلومات RTTI. |
| virtual [GetHashCode](./gethashcode/)(T) const | يحصل على رمز التجزئة لكائن ما. |

## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
