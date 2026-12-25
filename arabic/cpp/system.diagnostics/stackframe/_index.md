---
title: "فئة System::Diagnostics::StackFrame"
linktitle: "إطار المكدس"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Diagnostics::StackFrame. يحصل على معلومات حول إطار مكدس واحد. مخصص لـ MSVS فقط. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل و/أو أخطاء التأكيد. دائمًا قم بلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 500
url: /ar/cpp/system.diagnostics/stackframe/
---
## StackFrame class


يحصل على معلومات حول إطار مكدس واحد. MSVS فقط. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) . لا تقم بإنشاء مثيل من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. دائمًا قم بلف هذه الفئة داخل مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class StackFrame : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [GetFileColumnNumber](./getfilecolumnnumber/)() | يحصل على رقم العمود. |
| virtual [GetFileLineNumber](./getfilelinenumber/)() | يحصل على رقم السطر. |
| virtual [GetFileName](./getfilename/)() | يحصل على اسم الملف. |
| [GetMethod](./getmethod/)() | يحصل على معلومات الطريقة. |
| [operator=](./operator=/)(const StackFrame\&) const | لا تغيير. |
| [StackFrame](./stackframe/)(int) | ينشئ إطار مكدس عند إزاحة المكدس الحالية. |
| [StackFrame](./stackframe/)(const StackFrame\&) | لا نسخ. |
| virtual [~StackFrame](./~stackframe/)() | المدمر. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
