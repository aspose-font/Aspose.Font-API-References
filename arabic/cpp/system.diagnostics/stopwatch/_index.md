---
title: "فئة System::Diagnostics::Stopwatch"
linktitle: "Stopwatch"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Diagnostics::Stopwatch. تسمح بقياس الوقت. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء مثيل من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. دائمًا قم بلف هذه الفئة داخل مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 700
url: /ar/cpp/system.diagnostics/stopwatch/
---
## Stopwatch class


يسمح بقياس الوقت. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) . لا تقم بإنشاء مثيل من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. دائمًا قم بلف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class Stopwatch : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Elapsed](./get_elapsed/)() const | يحصل على الوقت الإجمالي المنقضي المقاس بواسطة المثيل الحالي. |
| [get_ElapsedMilliseconds](./get_elapsedmilliseconds/)() const | يحصل على الوقت الإجمالي المنقضي المقاس بواسطة المثيل الحالي، بالمللي ثانية. |
| [get_ElapsedTicks](./get_elapsedticks/)() const | يحصل على الوقت الإجمالي المنقضي المقاس بواسطة المثيل الحالي، بوحدات نبضات المؤقت. |
| [get_IsRunning](./get_isrunning/)() const | يتحقق مما إذا كان الـ Stopwatch يعمل. |
| [Reset](./reset/)() | يوقف قياس الوقت، ويضبط الفاصل المقاس إلى الصفر. |
| [Restart](./restart/)() | يضبط الفاصل المقاس إلى الصفر، ثم يبدأ قياس الوقت. |
| [Start](./start/)() | يبدأ قياس الوقت. |
| static [StartNew](./startnew/)() | ينشئ كائنًا جديدًا من [Stopwatch](./) ويبدأ القياس. |
| [Stop](./stop/)() | يوقف قياس الوقت. |
| [Stopwatch](./stopwatch/)() | معلومات RTTI. |
| virtual [~Stopwatch](./~stopwatch/)() | المدمر. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
