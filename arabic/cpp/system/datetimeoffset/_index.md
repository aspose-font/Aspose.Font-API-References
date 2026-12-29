---
title: "System::DateTimeOffset فئة"
linktitle: "DateTimeOffset"
second_title: "Aspose.Font لـ C++"
description: "System::DateTimeOffset فئة. يحتوي على التاريخ والوقت بالنسبة إلى التوقيت العالمي المنسق. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() . لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، حيث سيسبّب ذلك أخطاءً وقت التشغيل أو أعطال تأكيدية. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1900
url: /ar/cpp/system/datetimeoffset/
---
## DateTimeOffset class


يحتوي على التاريخ والوقت بالنسبة إلى التوقيت العالمي المنسق. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../makeobject/) . لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، حيث سيسبّب ذلك أخطاءً وقت التشغيل أو أعطال تأكيدية. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class DateTimeOffset
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Add](./add/)(TimeSpan) const | يضيف فاصلًا زمنيًا محددًا إلى كائن [DateTimeOffset](./). |
| [AddDays](./adddays/)(double) const | يضيف عددًا محددًا من الأيام إلى كائن [DateTimeOffset](./). |
| [AddHours](./addhours/)(double) const | يضيف عددًا محددًا من الساعات إلى كائن [DateTimeOffset](./). |
| [AddMilliseconds](./addmilliseconds/)(double) const | يضيف عددًا محددًا من المللي ثانية إلى كائن [DateTimeOffset](./). |
| [AddMinutes](./addminutes/)(double) const | يضيف عددًا محددًا من الدقائق إلى كائن [DateTimeOffset](./). |
| [AddMonths](./addmonths/)(int) const | يضيف عددًا محددًا من الشهور إلى كائن [DateTimeOffset](./). |
| [AddSeconds](./addseconds/)(double) const | يضيف عددًا محددًا من الثواني إلى كائن [DateTimeOffset](./). |
| [AddTicks](./addticks/)(int64_t) const | يضيف عددًا محددًا من ticks إلى كائن [DateTimeOffset](./). |
| [AddYears](./addyears/)(int) const | يضيف عددًا محددًا من السنوات إلى كائن [DateTimeOffset](./). |
| static [Compare](./compare/)(const DateTimeOffset\&, const DateTimeOffset\&) | يقارن كائنين من نوع [DateTimeOffset](./). |
| [CompareTo](./compareto/)(const DateTimeOffset\&) const | يقارن كائنين من نوع [DateTimeOffset](./). |
| [CompareTo](./compareto/)(const SharedPtr\<Object\>\&) const | يقارن كائنين من نوع [DateTimeOffset](./). |
| [DateTimeOffset](./datetimeoffset/)() | المنشئ الافتراضي. |
| [DateTimeOffset](./datetimeoffset/)(DateTime) | منشئ. |
| [DateTimeOffset](./datetimeoffset/)(int64_t, TimeSpan) | منشئ. |
| [DateTimeOffset](./datetimeoffset/)(DateTime, TimeSpan) | منشئ. |
| [DateTimeOffset](./datetimeoffset/)(int, int, int, int, int, int, TimeSpan) | منشئ. |
| [DateTimeOffset](./datetimeoffset/)(int, int, int, int, int, int, int, TimeSpan) | منشئ. |
| [DateTimeOffset](./datetimeoffset/)(int, int, int, int, int, int, int, const SharedPtr\<Globalization::Calendar\>\&, TimeSpan) | منشئ. |
| static [Equals](./equals/)(const DateTimeOffset\&, const DateTimeOffset\&) | يتحقق مما إذا كان كائنان من نوع [DateTimeOffset](./) يمثلان نفس نقطة الزمن. |
| [Equals](./equals/)(const DateTimeOffset\&) const | يتحقق مما إذا كان كائنان من نوع [DateTimeOffset](./) يمثلان نفس نقطة الزمن. |
| [Equals](./equals/)(const SharedPtr\<Object\>\&) const | يتحقق مما إذا كان كائنان من نوع [DateTimeOffset](./) يمثلان نفس نقطة الزمن. |
| [EqualsExact](./equalsexact/)(const DateTimeOffset\&) const | يتحقق مما إذا كان كائنان من نوع [DateTimeOffset](./) يمثلان نفس نقطة الزمن ولهما نفس الإزاحة. |
| [EqualsExact](./equalsexact/)(const SharedPtr\<Object\>\&) const | يتحقق مما إذا كان كائنان من نوع [DateTimeOffset](./) يمثلان نفس نقطة الزمن ولهما نفس الإزاحة. |
| static [FromFileTime](./fromfiletime/)(int64_t) | [Convert](../convert/)[Windows](../../system.windows/) وقت الملف إلى تاريخ ووقت مع إزاحة الوقت المحلي. |
| static [FromUnixTimeMilliseconds](./fromunixtimemilliseconds/)(int64_t) | [Convert](../convert/) الوقت اليونيكس إلى كائن [DateTimeOffset](./). |
| static [FromUnixTimeSeconds](./fromunixtimeseconds/)(int64_t) | [Convert](../convert/) الوقت اليونيكس إلى كائن [DateTimeOffset](./). |
| [get_Date](./get_date/)() const | يحصل على مكوّن التاريخ للكائن الحالي. |
| [get_DateTime](./get_datetime/)() const | يحصل على قيمة [DateTime](../datetime/). |
| [get_Day](./get_day/)() const | يحصل على يوم الشهر للكائن الحالي. |
| [get_DayOfWeek](./get_dayofweek/)() const | يحصل على يوم الأسبوع للكائن الحالي. |
| [get_DayOfYear](./get_dayofyear/)() const | يحصل على يوم السنة للكائن الحالي. |
| [get_Hour](./get_hour/)() const | يحصل على مكوّن الساعة للكائن الحالي. |
| [get_LocalDateTime](./get_localdatetime/)() const | يحصل على قيمة [DateTime](../datetime/) التي تمثّل التاريخ والوقت المحلي. |
| [get_Millisecond](./get_millisecond/)() const | يحصل على مكوّن الميللي ثانية للكائن الحالي. |
| [get_Minute](./get_minute/)() const | يحصل على مكوّن الدقيقة للكائن الحالي. |
| [get_Month](./get_month/)() const | يحصل على مكوّن الشهر للكائن الحالي. |
| static [get_Now](./get_now/)() | يحصل على [DateTimeOffset](./) الذي تم تعيين تاريخ ووقت له إلى الوقت المحلي الحالي وتم تعيين الإزاحة إلى إزاحة الوقت المحلي. |
| [get_Offset](./get_offset/)() const | يحصل على الإزاحة من توقيت UTC. |
| [get_Second](./get_second/)() const | يحصل على مكوّن الثانية للكائن الحالي. |
| [get_Ticks](./get_ticks/)() const | يحصل على عدد الـ ticks للكائن الحالي. |
| [get_TimeOfDay](./get_timeofday/)() const | يحصل على وقت اليوم للكائن الحالي. |
| [get_UtcDateTime](./get_utcdatetime/)() const | يحصل على قيمة [DateTime](../datetime/) التي تمثّل تاريخ ووقت UTC. |
| static [get_UtcNow](./get_utcnow/)() | يحصل على [DateTimeOffset](./) الذي تم تعيين تاريخ ووقت له إلى توقيت UTC الحالي وإزاحته هي [TimeSpan::Zero](../timespan/zero/). |
| [get_UtcTicks](./get_utcticks/)() const | يحصل على عدد الـ ticks للكائن الحالي بتوقيت UTC. |
| [get_Year](./get_year/)() const | يحصل على مكوّن السنة للكائن الحالي. |
| [GetHashCode](./gethashcode/)() const | يحصل على رمز التجزئة للكائن [DateTimeOffset](./) الحالي. |
| [IsNull](./isnull/)() const |  |
| [operator!=](./operator!=/)(const DateTimeOffset\&) const | يحدد ما إذا كان الكائن الحالي والكائن [DateTimeOffset](./) المحدد يمثلان قيم تاريخ ووقت متميزة. |
| [operator!=](./operator!=/)(std::nullptr_t) const |  |
| [operator+](./operator+/)(TimeSpan) const | يرجع نسخة جديدة من فئة [DateTimeOffset](./) التي تمثّل قيمة التاريخ والوقت التي هي مجموع القيمة التي يمثلها الكائن الحالي والفاصل الزمني المحدد. |
| [operator-](./operator-/)(TimeSpan) const | يرجع نسخة جديدة من فئة [DateTimeOffset](./) التي تمثّل قيمة التاريخ والوقت الناتجة عن طرح الفاصل الزمني المحدد من القيمة التي يمثلها الكائن الحالي. |
| [operator-](./operator-/)(const DateTimeOffset\&) const | يرجع نسخة من فئة [TimeSpan](../timespan/) التي تمثّل الفاصل الزمني بين قيم التاريخ والوقت التي يمثلها الكائنان الحالي والمحدد. |
| [operator<](./operator_/)(const DateTimeOffset\&) const | يحدد ما إذا كان الكائن الحالي يمثل قيمة التاريخ والوقت التي هي أسبق من القيمة التي يمثلها الكائن [DateTimeOffset](./) المحدد. |
| [operator<](./operator_/)(std::nullptr_t) const |  |
| [operator<=](./operator_=/)(const DateTimeOffset\&) const | يحدد ما إذا كان الكائن الحالي يمثل قيمة التاريخ والوقت التي هي أسبق أو مساوية للقيمة التي يمثلها كائن [DateTimeOffset](./) المحدد. |
| [operator<=](./operator_=/)(std::nullptr_t) const |  |
| [operator==](./operator==/)(const DateTimeOffset\&) const | يحدد ما إذا كان الكائن الحالي وكائن [DateTimeOffset](./) المحدد يمثلان نفس قيمة التاريخ والوقت. |
| [operator==](./operator==/)(std::nullptr_t) const |  |
| [operator>](./operator_/)(const DateTimeOffset\&) const | يحدد ما إذا كان الكائن الحالي يمثل قيمة التاريخ والوقت التي هي لاحقة للقيمة التي يمثلها كائن [DateTimeOffset](./) المحدد. |
| [operator>](./operator_/)(std::nullptr_t) const |  |
| [operator>=](./operator_=/)(const DateTimeOffset\&) const | يحدد ما إذا كان الكائن الحالي يمثل قيمة التاريخ والوقت التي هي لاحقة أو مساوية للقيمة التي يمثلها كائن [DateTimeOffset](./) المحدد. |
| [operator>=](./operator_=/)(std::nullptr_t) const |  |
| static [Parse](./parse/)(const String\&) | يحوّل السلسلة المحددة إلى ما يعادل [DateTimeOffset](./). |
| static [Parse](./parse/)(const String\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles) | يحوّل السلسلة المحددة إلى كائن [DateTimeOffset](./) باستخدام موفر الصيغة المحدد ونمط التنسيق. |
| static [ParseExact](./parseexact/)(const String\&, const String\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles) | يحوّل السلسلة المحددة إلى كائن [DateTimeOffset](./) باستخدام الصيغة المحددة، موفر الصيغة ونمط التنسيق. |
| static [ParseExact](./parseexact/)(const String\&, const ArrayPtr\<String\>\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles) | يحوّل السلسلة المحددة إلى كائن [DateTimeOffset](./) باستخدام الصيغ المحددة، موفر الصيغة ونمط التنسيق. |
| [Subtract](./subtract/)(TimeSpan) const | يطرح فاصلًا زمنيًا محددًا من الكائن الحالي. |
| [Subtract](./subtract/)(const DateTimeOffset\&) const | يطرح قيمة [DateTimeOffset](./) محددة من الكائن الحالي. |
| [ToFileTime](./tofiletime/)() const | يحوّل الكائن الحالي إلى وقت ملف [Windows](../../system.windows/). |
| [ToLocalTime](./tolocaltime/)() const | يحوّل الكائن الحالي إلى كائن يمثل الوقت المحلي. |
| [ToOffset](./tooffset/)(TimeSpan) const | يستبدل إزاحة الكائن الحالي بالإزاحة المحددة. |
| [ToString](./tostring/)(const String\&, const SharedPtr\<IFormatProvider\>\&) const | يحوّل الكائن الحالي إلى سلسلة باستخدام الصيغة المحددة وموفر الصيغة. |
| [ToString](./tostring/)(const SharedPtr\<IFormatProvider\>\&) const | يحوّل الكائن الحالي إلى سلسلة باستخدام موفر الصيغة المحدد. |
| [ToString](./tostring/)(const String\&) const | يحوّل الكائن الحالي إلى سلسلة باستخدام الصيغة المحددة. |
| [ToString](./tostring/)() const | يحوّل الكائن الحالي إلى سلسلة. |
| [ToUniversalTime](./touniversaltime/)() const | يحوّل الكائن الحالي إلى كائن يمثل الوقت بتنسيق UTC. |
| [ToUnixTimeMilliseconds](./tounixtimemilliseconds/)() const | يحصل على المللي ثانية المنقضية منذ بداية حقبة Unix. |
| [ToUnixTimeSeconds](./tounixtimeseconds/)() const | يحصل على الثواني المنقضية منذ بداية حقبة Unix. |
| static [TryParse](./tryparse/)(const String\&, DateTimeOffset\&) | يحاول تحويل السلسلة المحددة إلى كائن [DateTimeOffset](./). |
| static [TryParse](./tryparse/)(const String\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles, DateTimeOffset\&) | يحاول تحويل السلسلة المحددة إلى كائن [DateTimeOffset](./) باستخدام موفر الصيغة المحدد ونمط التنسيق. |
| static [TryParseExact](./tryparseexact/)(const String\&, const ArrayPtr\<String\>\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles, DateTimeOffset\&) | يحاول تحويل السلسلة المحددة إلى كائن [DateTimeOffset](./) باستخدام الصيغ المحددة، موفر الصيغة ونمط التنسيق. |
| static [TryParseExact](./tryparseexact/)(const String\&, const String\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles, DateTimeOffset\&) | يحاول تحويل السلسلة المحددة إلى كائن [DateTimeOffset](./) باستخدام الصيغة المحددة، موفر الصيغة ونمط التنسيق. |
| static [Type](./type/)() | يعيد كائن [TypeInfo](../typeinfo/) يمثل بنية [TimeSpan](../timespan/). |
## الحقول

| حقل | الوصف |
| --- | --- |
| static constexpr [MaxOffset](./maxoffset/) | يسترجع الإزاحة القصوى بالتيكات. |
| static [MaxValue](./maxvalue/) | يسترجع القيمة العظمى لـ [DateTimeOffset](./). |
| static constexpr [MinOffset](./minoffset/) | يسترجع الإزاحة الدنيا بالتيكات. |
| static [MinValue](./minvalue/) | يسترجع القيمة الأقدم لـ [DateTimeOffset](./). |
| static [UnixEpoch](./unixepoch/) | يسترجع بداية حقبة يونكس. |
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
