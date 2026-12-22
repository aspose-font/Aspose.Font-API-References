---
title: "الفئة System::Threading::Semaphore"
linktitle: "Semaphore"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::Threading::Semaphore. تنفيذ Semaphore. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أعطال في التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1300
url: /ar/cpp/system.threading/semaphore/
---
## Semaphore class


[Semaphore](./) implementation. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class Semaphore : public System::Threading::WaitHandle
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Release](./release/)() | يفرج القفل على الـ semaphore. |
| [Release](./release/)(int) | يفرج عدة أقفال على الـ semaphore. |
| virtual [Reset](./reset/)() | يضبط الـ semaphore إلى حالة غير مُشار إليها. غير مدعوم. |
| [Semaphore](./semaphore/)(int, int) | معلومات RTTI. |
| [Semaphore](./semaphore/)(int, int, const String\&) | ينشئ semaphore مسمى. |
| [Semaphore](./semaphore/)(int, int, const String\&, bool\&) | ينشئ semaphore مسمى. |
| virtual [Set](./set/)() | يضبط semaphore إلى حالة الإشارة. غير مدعوم. |
| [WaitOne](./waitone/)() override | يقفل semaphore. يقوم بالانتظار غير المحدود إذا كان ضرورياً. |
| [WaitOne](./waitone/)(int) override | يقفل semaphore. يقوم بالانتظار إذا كان ضرورياً. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [WaitTimeout](../waithandle/waittimeout/) | قيمة خاصة تُرجعها الدالة وإلا تُعيد فهرس الكائن المُشار إليه في المصفوفة، إذا تجاوز المهلة ولم يحدث أي إشارة. |
## انظر أيضًا

* Class [WaitHandle](../waithandle/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
