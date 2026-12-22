---
title: "فئة System::ICustomFormatter"
linktitle: "ICustomFormatter"
second_title: "Aspose.Font لـ C++"
description: "فئة System::ICustomFormatter. تُعرّف طريقة تقوم بتنسيق مخصص لتمثيل نصي لقيمة يُمثّلها الكائن المحدد. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 3800
url: /ar/cpp/system/icustomformatter/
---
## ICustomFormatter class


تُعرّف طريقة تقوم بتنسيق مخصص لتمثيل نصي لقيمة يُمثّلها الكائن المحدد. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class ICustomFormatter : public virtual System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Format](./format/)(System::String, System::SharedPtr\<System::Object\>, System::SharedPtr\<System::IFormatProvider\>) | يرجع تمثيلاً نصيًا لقيمة يُمثّلها الكائن الحالي باستخدام التنسيق المحدد. |
## انظر أيضًا

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
