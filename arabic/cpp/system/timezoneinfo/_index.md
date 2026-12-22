---
title: "الفئة System::TimeZoneInfo"
linktitle: "TimeZoneInfo"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::TimeZoneInfo. تمثل معلومات تصف منطقة زمنية معينة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() function. لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. يجب دائماً تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 7200
url: /ar/cpp/system/timezoneinfo/
---
## TimeZoneInfo class


تمثل معلومات تصف منطقة زمنية معينة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/) function. لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. يجب دائماً تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class TimeZoneInfo : public System::IEquatable<TimeZoneInfoPtr>
```

## Nested classes

* Class [AdjustmentRule](./adjustmentrule/)
* Class [TransitionTime](./transitiontime/)
## الطرق

| طريقة | الوصف |
| --- | --- |
| static [ClearCachedData](./clearcacheddata/)() | مسح البيانات المخزنة مؤقتاً للمنطقة الزمنية. |
| static [ConvertTime](./converttime/)(DateTime, const TimeZoneInfoPtr\&, const TimeZoneInfoPtr\&) | [Convert](../convert/) الوقت من منطقة زمنية إلى أخرى. |
| static [ConvertTime](./converttime/)(const DateTimeOffset\&, const TimeZoneInfoPtr\&) | [Convert](../convert/) الوقت إلى الوقت في منطقة زمنية محددة. |
| static [ConvertTime](./converttime/)(DateTime, const TimeZoneInfoPtr\&) | [Convert](../convert/) الوقت إلى الوقت في منطقة زمنية محددة. |
| static [ConvertTimeBySystemTimeZoneId](./converttimebysystemtimezoneid/)(DateTime, const String\&) | [Convert](../convert/) الوقت إلى الوقت في منطقة زمنية محددة. |
| static [ConvertTimeBySystemTimeZoneId](./converttimebysystemtimezoneid/)(const DateTimeOffset\&, const String\&) | [Convert](../convert/) الوقت إلى الوقت في منطقة زمنية محددة. |
| static [ConvertTimeBySystemTimeZoneId](./converttimebysystemtimezoneid/)(DateTime, const String\&, const String\&) | [Convert](../convert/) الوقت إلى الوقت في منطقة زمنية محددة. |
| static [ConvertTimeFromUtc](./converttimefromutc/)(DateTime, const TimeZoneInfoPtr\&) | يحوّل الوقت بتوقيت UTC إلى الوقت في منطقة زمنية محددة. |
| static [ConvertTimeToUtc](./converttimetoutc/)(DateTime, const TimeZoneInfoPtr\&) | يحوّل الوقت إلى توقيت UTC. |
| static [ConvertTimeToUtc](./converttimetoutc/)(DateTime) | يحوّل الوقت إلى توقيت UTC. |
| static [ConvertTimeToUtcNoThrow](./converttimetoutcnothrow/)(DateTime) | يحوّل الوقت إلى توقيت UTC. للاستخدام الداخلي. |
| static [CreateCustomTimeZone](./createcustomtimezone/)(const String\&, TimeSpan, const String\&, const String\&, const String\&, const ArrayPtr\<AdjustmentRulePtr\>\&, bool) | ينشئ منطقة زمنية مخصصة. |
| static [CreateCustomTimeZone](./createcustomtimezone/)(const String\&, TimeSpan, const String\&, const String\&, const String\&, const ArrayPtr\<AdjustmentRulePtr\>\&) | ينشئ منطقة زمنية مخصصة. |
| static [CreateCustomTimeZone](./createcustomtimezone/)(const String\&, TimeSpan, const String\&, const String\&) | ينشئ منطقة زمنية مخصصة. |
| [Equals](./equals/)(SharedPtr\<Object\>) override |  |
| [Equals](./equals/)(TimeZoneInfoPtr) override | يحدد ما إذا كان الكائن الحالي والكائن المحدد متساويين. |
| static [FindSystemTimeZoneById](./findsystemtimezonebyid/)(const String\&) | يحصل على المنطقة الزمنية ذات المعرف المحدد. |
| [get_BaseUtcOffset](./get_baseutcoffset/)() const | يعيد نسخة من [TimeSpan](../timespan/) تمثل فترة زمنية بين التوقيت القياسي للمنطقة الزمنية الحالية وتوقيت UTC. |
| [get_DaylightName](./get_daylightname/)() const | يحصل على اسم التوقيت الصيفي للمنطقة الزمنية الحالية. |
| [get_DisplayName](./get_displayname/)() const | يحصل على اسم المنطقة الزمنية الحالية. |
| [get_Id](./get_id/)() const | يعيد معرف المنطقة الزمنية التي يمثلها الكائن الحالي. |
| static [get_Local](./get_local/)() | يعيد نسخة من [TimeZoneInfo](./) تمثل منطقة زمنية محلية. |
| [get_StandardName](./get_standardname/)() const | يحصل على اسم التوقيت القياسي للمنطقة الزمنية الحالية. |
| [get_SupportsDaylightSavingTime](./get_supportsdaylightsavingtime/)() const | يحصل على علامة تشير ما إذا كانت المنطقة الزمنية لديها قواعد التوقيت الصيفي. |
| static [get_Utc](./get_utc/)() | يعيد نسخة من [TimeZoneInfo](./) تمثل منطقة زمنية بتوقيت UTC. |
| [GetAdjustmentRules](./getadjustmentrules/)() const | يعيد مصفوفة تتكون من كائنات [AdjustmentRule](./adjustmentrule/) التي تمثل قواعد التعديل التي تُطبق على كائن [TimeZoneInfo](./) الحالي. |
| [GetAmbiguousTimeOffsets](./getambiguoustimeoffsets/)(DateTime) const | يحصل على تواريخ وأوقات UTC التي يمكن ربطها بتاريخ ووقت محددين. |
| [GetAmbiguousTimeOffsets](./getambiguoustimeoffsets/)(const DateTimeOffset\&) const | يحصل على تواريخ وأوقات UTC التي يمكن ربطها بتاريخ ووقت محددين. |
| [GetHashCode](./gethashcode/)() const override | نظير طريقة C# [Object.GetHashCode()](../object/gethashcode/). يتيح تجزئة الكائنات المخصصة. |
| static [GetSystemTimeZones](./getsystemtimezones/)() | يحصل على مجموعة مرتبة من جميع المناطق الزمنية المتاحة على النظام المحلي. |
| [GetUtcOffset](./getutcoffset/)(DateTime) const | يحسب الفرق بين الوقت في هذه المنطقة الزمنية ومنطقة UTC لتاريخ ووقت محددين. |
| [GetUtcOffset](./getutcoffset/)(const DateTimeOffset\&) const | يحسب الفرق بين الوقت في هذه المنطقة الزمنية ومنطقة UTC لتاريخ ووقت محددين. |
| static [GetUtcOffsetFromUtc](./getutcoffsetfromutc/)(DateTime, const TimeZoneInfoPtr\&) | دالة مساعدة داخلية تُعيد إزاحة UTC لتاريخ‑وقت UTC في منطقة زمنية محددة. للاستخدام الداخلي فقط. |
| static [GetUtcOffsetFromUtc](./getutcoffsetfromutc/)(DateTime, const TimeZoneInfoPtr\&, bool\&, bool\&) | دالة مساعدة داخلية تُعيد إزاحة UTC لتاريخ‑وقت UTC في منطقة زمنية محددة. للاستخدام الداخلي فقط. |
| [GetUtcOffsetNoThrow](./getutcoffsetnothrow/)(DateTime) const | يحسب الفرق بين الوقت في هذه المنطقة الزمنية ومنطقة توقيت UTC لتاريخ ووقت محددين. للاستخدام الداخلي فقط. |
| [HasSameRules](./hassamerules/)(const TimeZoneInfoPtr\&) const | يتحقق مما إذا كانت المناطق الزمنية الحالية وأخرى لها نفس قواعد التعديل. |
| [IsAmbiguousTime](./isambiguoustime/)(DateTime) const | يتحقق مما إذا كان التاريخ والوقت المحددان غامضين ويمكن ربطهما بالعديد من أوقات UTC. |
| [IsAmbiguousTime](./isambiguoustime/)(const DateTimeOffset\&) const | يتحقق مما إذا كان التاريخ والوقت المحددان غامضين ويمكن ربطهما بالعديد من أوقات UTC. |
| [IsDaylightSavingTime](./isdaylightsavingtime/)(DateTime) const | يتحقق مما إذا كان التاريخ والوقت المحددان يقعان ضمن نطاق التوقيت الصيفي. |
| [IsDaylightSavingTime](./isdaylightsavingtime/)(const DateTimeOffset\&) const | يتحقق مما إذا كان التاريخ والوقت المحددان يقعان ضمن نطاق التوقيت الصيفي. |
| [IsDaylightSavingTimeNoThrow](./isdaylightsavingtimenothrow/)(DateTime) const | يتحقق مما إذا كان التاريخ والوقت المحددان يقعان ضمن نطاق التوقيت الصيفي. |
| [IsInvalidTime](./isinvalidtime/)(DateTime) const | يتحقق مما إذا كان التاريخ والوقت المحددان غير صالحين. |
| [ToString](./tostring/)() const override | تمثيل مماثل لـ C# [Object.ToString()](../object/tostring/) . يتيح تحويل الكائنات المخصصة إلى سلسلة. |
| static [TransitionTimeToDateTime](./transitiontimetodatetime/)(int32_t, const TransitionTime\&) | دالة مساعدة تُحوِّل سنة و[TransitionTime](./transitiontime/) إلى [DateTime](../datetime/). |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [AdjustmentRulePtr](./adjustmentruleptr/) | اسم مستعار لمؤشر مشترك إلى نسخة من فئة [AdjustmentRule](./adjustmentrule/). |
## انظر أيضًا

* Class [IEquatable](../iequatable/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
