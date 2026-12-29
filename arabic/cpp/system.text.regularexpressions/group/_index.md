---
title: "System::Text::RegularExpressions::Group فئة"
linktitle: "Group"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Text::RegularExpressions::Group. نتيجة المطابقة التي تم إجراؤها بواسطة مجموعة التقاط واحدة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() function. لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 300
url: /ar/cpp/system.text.regularexpressions/group/
---
## Group class


نتيجة المطابقة التي تم إجراؤها بواسطة مجموعة التقاط واحدة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) function. لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class Group : public System::Text::RegularExpressions::Capture
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AddCapture](./addcapture/)(const CapturePtr\&) | يضيف عملية التقاط إلى المجموعة. |
| [get_Captures](./get_captures/)() | يحصل على عمليات الالتقاط المتاحة. |
| [get_Success](./get_success/)() | يتحقق مما إذا كانت عملية الالتقاط ناجحة لهذه المجموعة. |
| [Group](./group/)(const UStringPtr\&, int, int) | منشئ. |
| [Group](./group/)() | منشئ مجموعة فارغة. |
## انظر أيضًا

* Class [Capture](../capture/)
* Namespace [System::Text::RegularExpressions](../)
* Library [Aspose.Font for C++](../../)
