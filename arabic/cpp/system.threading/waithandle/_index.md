---
title: "System::Threading::WaitHandle class"
linktitle: "WaitHandle"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Threading::WaitHandle. فئة أساسية للبدء في الانتظار. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() function. لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء تأكيد. دائمًا قم بلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2000
url: /ar/cpp/system.threading/waithandle/
---
## WaitHandle class


فئة أساسية للبدء في الانتظار. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) function. لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء تأكيد. دائمًا قم بلف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class WaitHandle : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Close](./close/)() | يطلق أي مورد مرتبط بالمقبض. |
| [get_Handle](./get_handle/)() | يحصل على المقبض. |
| static [WaitAll](./waitall/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, int) | معلومات RTTI. |
| static [WaitAll](./waitall/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, TimeSpan) | ينتظر جميع المقابض لتصبح نشطة. |
| static [WaitAll](./waitall/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&) | ينتظر جميع المقابض لتصبح نشطة. |
| static [WaitAny](./waitany/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, int) | ينتظر أي من المقابض لتصبح نشطة. |
| static [WaitAny](./waitany/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, TimeSpan) | ينتظر أي من المقابض لتصبح نشطة. |
| static [WaitAny](./waitany/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&) | ينتظر أي من المقابض لتصبح نشطة. |
| virtual [WaitOne](./waitone/)() | ينتظر المقبض لتصبح نشطًا لفترة غير محدودة. |
| virtual [WaitOne](./waitone/)(int) | ينتظر المقبض لتصبح نشطًا. |
| virtual [WaitOne](./waitone/)(TimeSpan) | ينتظر المقبض لتصبح نشطًا. |
| virtual [WaitOne](./waitone/)(int, bool) | ينتظر المقبض لتصبح نشطًا. |
| virtual [~WaitHandle](./~waithandle/)() | المدمر. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [WaitTimeout](./waittimeout/) | قيمة خاصة تُرجعها الدالة وإلا تُعيد فهرس الكائن المُشار إليه في المصفوفة، إذا تجاوز المهلة ولم يحدث أي إشارة. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
