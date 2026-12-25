---
title: "فئة System::Reflection::MethodBase"
linktitle: "MethodBase"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Reflection::MethodBase. معلومات أساسية عن الطريقة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 800
url: /ar/cpp/system.reflection/methodbase/
---
## MethodBase class


معلومات أساسية عن الطريقة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class MethodBase : public System::Reflection::MemberInfo
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_MemberType](./get_membertype/)() const override | تشير إلى نوع العضو - طريقة، مُنشئ، حدث، وما إلى ذلك. |
| static [GetCurrentMethod](./getcurrentmethod/)(const String\&) | هذه الطريقة تسمح بالحصول على اسم الطريقة الحالية. يقوم المترجم باستبدال ASPOSE_CURRENT_FUNCTION كمعامل تلقائيًا. |
| [MEMBER_FUNCTION_MAKE_OBJECT](./member_function_make_object/)(MethodBase, CODEPORTING_ARGS(const String\&full_name), CODEPORTING_ARGS(full_name)) |  |
| [MethodBase](./methodbase/)() | يُنشئ نسخة جديدة من فئة [MethodBase](./). |
## انظر أيضًا

* Class [MemberInfo](../memberinfo/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
