---
title: "فئة System::IEquatable"
linktitle: "IEquatable"
second_title: "Aspose.Font لـ C++"
description: "فئة System::IEquatable. تحدد طريقة تحدد مساواة كائنين. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 4000
url: /ar/cpp/system/iequatable/
---
## IEquatable class


تحدد طريقة تحدد مساواة كائنين. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
template<typename T>class IEquatable : public virtual System::Object
```


| معامل | الوصف |
| --- | --- |
| T | نوع الكائنات المقارنة |
## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Equals](./equals/)(T) | يحدد ما إذا كان الكائن الحالي والكائن المحدد متساويين. |

## انظر أيضًا

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
