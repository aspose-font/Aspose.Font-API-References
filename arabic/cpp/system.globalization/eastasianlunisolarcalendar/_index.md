---
title: "System::Globalization::EastAsianLunisolarCalendar فئة"
linktitle: "EastAsianLunisolarCalendar"
second_title: "Aspose.Font لـ C++"
description: "System::Globalization::EastAsianLunisolarCalendar فئة. تقويم شرق آسيوي قمري شمسي. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء وقت التشغيل و/أو أعطال تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 800
url: /ar/cpp/system.globalization/eastasianlunisolarcalendar/
---
## EastAsianLunisolarCalendar class


تقويم شرق آسيوي قمري شمسي. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class EastAsianLunisolarCalendar : public System::Globalization::Calendar
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_AlgorithmType](./get_algorithmtype/)() const override | معلومات RTTI. |
| [GetCelestialStem](./getcelestialstem/)(int) const | يحصل على الساق السماوي. |
| virtual [GetSexagenaryYear](./getsexagenaryyear/)(DateTime) const | يحصل على السنة في الدورة الستينية. |
| [GetTerrestrialBranch](./getterrestrialbranch/)(int) const | يحصل على الفرع الأرضي. |
## انظر أيضًا

* Class [Calendar](../calendar/)
* Namespace [System::Globalization](../)
* Library [Aspose.Font for C++](../../)
