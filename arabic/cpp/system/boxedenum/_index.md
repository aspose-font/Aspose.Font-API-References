---
title: "System::BoxedEnum class"
linktitle: "BoxedEnum"
second_title: "Aspose.Font لـ C++"
description: "System::BoxedEnum class. يمثل قيمة تعداد مغلفة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 900
url: /ar/cpp/system/boxedenum/
---
## BoxedEnum class


يمثل قيمة تعداد مغلفة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
template<typename E,typename UT>class BoxedEnum : public System::BoxedValue<typename std::underlying_type<E>::type>
```


| معامل | الوصف |
| --- | --- |
| ه | نوع قيمة التعداد |
| UT | النوع الأساسي للتعداد **E** |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [BoxedEnum](./boxedenum/)(E) | ينشئ نسخة تمثل قيمة التعداد المحددة. |
| [GetUnsignedLongLongValue](./getunsignedlonglongvalue/)() const override | يحوّل قيمة ثابت التعداد المغلف إلى قيمة عدد صحيح 64‑بت. |
| [IsBoxedEnum](./isboxedenum/)() override | يحدد ما إذا كان الكائن الحالي يمثل قيمة مغلفة من نوع تعداد. |
| [ToString](./tostring/)() const override | يحوّل القيمة المغلفة التي يمثلها الكائن الحالي إلى سلسلة. |

## انظر أيضًا

* Class [BoxedValue](../boxedvalue/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
