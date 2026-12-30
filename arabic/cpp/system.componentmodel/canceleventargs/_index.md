---
title: "فئة System::ComponentModel::CancelEventArgs"
linktitle: "CancelEventArgs"
second_title: "Aspose.Font لـ C++"
description: "فئة System::ComponentModel::CancelEventArgs. معلمات الحدث القابل للإلغاء. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيسبب أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 300
url: /ar/cpp/system.componentmodel/canceleventargs/
---
## CancelEventArgs class


معلمات الحدث القابل للإلغاء. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيسبب أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class CancelEventArgs : public System::EventArgs
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [CancelEventArgs](./canceleventargs/)(bool) | معلومات RTTI. |
| [CancelEventArgs](./canceleventargs/)() | منشئ؛ يضبط خاصية Cancel إلى false. |
| [get_Cancel](./get_cancel/)() | يحصل على قيمة تشير إلى ما إذا كان يجب إلغاء الحدث. |
| [set_Cancel](./set_cancel/)(bool) | يضبط قيمة تشير إلى ما إذا كان يجب إلغاء الحدث. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [Empty](../../system/eventargs/empty/) | عضو ثابت يمثل مؤشرًا مشتركًا "فارغًا" لـ [EventArgs](../../system/eventargs/) (مؤشر فارغ). |
## انظر أيضًا

* Class [EventArgs](../../system/eventargs/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
