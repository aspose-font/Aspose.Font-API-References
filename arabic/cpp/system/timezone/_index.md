---
title: "System::TimeZone class"
linktitle: "TimeZone"
second_title: "Aspose.Font لـ C++"
description: "System::TimeZone class. تمثل منطقة زمنية. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 7100
url: /ar/cpp/system/timezone/
---
## TimeZone class


تمثل منطقة زمنية. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class TimeZone : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [get_CurrentTimeZone](./get_currenttimezone/)() | يعيد نسخة جديدة من الفئة [TimeZone](./) التي تمثل المنطقة الزمنية الحالية. |
| virtual [get_DaylightName](./get_daylightname/)() const | يعيد اسماً لتوقيت الصيف للمنطقة الزمنية التي تمثلها الكائن الحالي. |
| virtual [get_StandardName](./get_standardname/)() const | يعيد اسماً لتوقيت القياسي للمنطقة الزمنية التي تمثلها الكائن الحالي. |
| virtual [GetDaylightChanges](./getdaylightchanges/)(int32_t) | يعيد فترة توقيت الصيف لسنة معينة. |
| virtual [GetUtcOffset](./getutcoffset/)(DateTime) | يعيد إزاحة UTC للوقت المحلي المحدد. |
| virtual [IsDaylightSavingTime](./isdaylightsavingtime/)(DateTime) | يحدد ما إذا كانت قيمة التاريخ والوقت التي يمثلها الكائن [DateTime](../datetime/) المحدد تقع ضمن نطاق توقيت الصيف للمنطقة الزمنية التي يمثلها الكائن [TimeZone](./) الحالي. |
## انظر أيضًا

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
