---
title: "System::Diagnostics::TraceListener class"
linktitle: "TraceListener"
second_title: "Aspose.Font لـ C++"
description: "System::Diagnostics::TraceListener class. واجهة للتفاعل مع معلومات التصحيح والتتبع. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 800
url: /ar/cpp/system.diagnostics/tracelistener/
---
## TraceListener class


واجهة للتفاعل مع معلومات التصحيح والتتبع. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. دائمًا قم بلف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class TraceListener : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Fail](./fail/)(System::String) | يكتب رسالة الفشل إلى المصحح. |
| virtual [Fail](./fail/)(System::String, System::String) | يكتب رسالة الفشل إلى المصحح. |
| virtual [Write](./write/)(System::String) | معلومات RTTI. |
| virtual [WriteLine](./writeline/)(System::String) | يكتب سطرًا إلى المصحح. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
