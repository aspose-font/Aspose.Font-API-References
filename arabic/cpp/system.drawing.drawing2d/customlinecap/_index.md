---
title: "System::Drawing::Drawing2D::CustomLineCap فئة"
linktitle: "CustomLineCap"
second_title: "Aspose.Font لـ C++"
description: "System::Drawing::Drawing2D::CustomLineCap class. تمثل قبعة خط معرفة من قبل المستخدم. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() function. لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 400
url: /ar/cpp/system.drawing.drawing2d/customlinecap/
---
## CustomLineCap class


تمثل قبعة خط معرفة من قبل المستخدم. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) . لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class CustomLineCap : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Clone](./clone/)() | يعيد نسخة من الكائن الحالي. |
| [CustomLineCap](./customlinecap/)(const SharedPtr\<GraphicsPath\>\&, const SharedPtr\<GraphicsPath\>\&, LineCap, float) | ينشئ نسخة جديدة من الفئة [CustomLineCap](./) class التي تمثل قبعة خط معرفة من قبل المستخدم بالخصائص المحددة. |
| [Dispose](./dispose/)() | يطلق جميع موارد نظام التشغيل التي حصل عليها الكائن الحالي. |
| [get_BaseCap](./get_basecap/)() const | يعيد قبعة الخط الأساسية التي تم إنشاء هذا القالب المخصص منها. |
| [get_BaseInset](./get_baseinset/)() const | يعيد المسافة بين الخط والغطاء. |
| [get_StrokeJoin](./get_strokejoin/)() const | يعيد قيمة [LineJoin](../linejoin/) التي تحدد كيفية ربط خطوط هذا الغطاء المخصص. |
| [get_WidthScale](./get_widthscale/)() const | يعيد مقياس هذا الغطاء المخصص. |
| [GetStrokeCaps](./getstrokecaps/)(LineCap\&, LineCap\&) | يحصل على أغطية الخط البداية والنهاية للغطاء المخصص الممثل بواسطة الكائن الحالي. |
| [set_BaseCap](./set_basecap/)(LineCap) | يضبط قيمة غطاء الخط الأساسي لهذا الغطاء المخصص. |
| [set_BaseInset](./set_baseinset/)(float) | يضبط المسافة بين الخط والغطاء. |
| [set_StrokeJoin](./set_strokejoin/)(LineJoin) | يضبط قيمة [LineJoin](../linejoin/) التي تحدد كيفية ربط خطوط هذا الغطاء المخصص. |
| [set_WidthScale](./set_widthscale/)(float) | يضبط قيمة المقياس لهذا الغطاء المخصص. |
| [SetStrokeCaps](./setstrokecaps/)(LineCap, LineCap) | يضبط أغطية الخط البداية والنهاية للغطاء المخصص الممثل بواسطة الكائن الحالي. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Drawing::Drawing2D](../)
* Library [Aspose.Font for C++](../../)
