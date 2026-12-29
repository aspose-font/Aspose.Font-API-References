---
title: "System::EventArgs class"
linktitle: "EventArgs"
second_title: "Aspose.Font لـ C++"
description: "System::EventArgs class. الفئة الأساسية للفئات التي تمثل سياقًا يُمرّر إلى المشتركين في الحدث عندما يتم تشغيل حدث. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبّب أخطاءً في وقت التشغيل و/أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2700
url: /ar/cpp/system/eventargs/
---
## EventArgs class


الفئة الأساسية للفئات التي تمثل سياقًا يُمرّر إلى المشتركين في الحدث عندما يتم تشغيل حدث. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبّب أخطاءً في وقت التشغيل و/أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class EventArgs : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [EventArgs](./eventargs/)() | منشئ. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [Empty](./empty/) | عضو ثابت يمثل مؤشرًا مشتركًا "فارغًا" لـ [EventArgs](./) (مؤشر null). |
## انظر أيضًا

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
