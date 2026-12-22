---
title: "System::Net::Http::Headers::NameValueHeaderValue فئة"
linktitle: "NameValueHeaderValue"
second_title: "Aspose.Font لـ C++"
description: "System::Net::Http::Headers::NameValueHeaderValue فئة. يمثل زوجًا من المفتاح/القيمة للاستخدام في الرؤوس. يجب تخصيص كائنات هذه الفئة باستخدام الدالة System::MakeObject() فقط. لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال تأكيدية. يجب دائمًا تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1400
url: /ar/cpp/system.net.http.headers/namevalueheadervalue/
---
## NameValueHeaderValue class


يمثل زوجًا من المفتاح/القيمة للاستخدام في الرؤوس. يجب تخصيص كائنات هذه الفئة باستخدام الدالة [System::MakeObject()](../../system/makeobject/) فقط. لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل أو أعطال تأكيدية. يجب دائمًا تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class NameValueHeaderValue : public virtual System::ICloneable
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Equals](./equals/)(System::SharedPtr\<Object\>) override | يقارن الكائنات باستخدام دلالات [Object.Equals](../../system/object/equals/) في C#. |
| static [Find](./find/)(System::SharedPtr\<ObjectCollection\<System::SharedPtr\<NameValueHeaderValue\>\>\>, String) | يبحث عن العنصر NameValueHeaderValue-class في مجموعة حسب الاسم المحدد. |
| [get_Name](./get_name/)() | إرجاع اسم النسخة الحالية. |
| [get_Value](./get_value/)() | الحصول على قيمة النسخة الحالية. |
| [GetHashCode](./gethashcode/)() const override | تمثيل مشابه لطريقة C# [Object.GetHashCode()](../../system/object/gethashcode/). يتيح تجزئة الكائنات المخصصة. |
| static [GetHashCode](./gethashcode/)(System::SharedPtr\<ObjectCollection\<System::SharedPtr\<NameValueHeaderValue\>\>\>) | إرجاع رمز تجزئة لجميع عناصر المجموعة. |
| static [GetNameValueLength](./getnamevaluelength/)(String, int32_t, System::SharedPtr\<NameValueHeaderValue\>\&) | يحوّل سلسلة مُمرَّرة من الفهرس المحدد إلى نسخة من الفئة [NameValueHeaderValue](./) class. |
| static [GetNameValueLength](./getnamevaluelength/)(String, int32_t, HeaderFunc\<System::SharedPtr\<NameValueHeaderValue\>\>, System::SharedPtr\<NameValueHeaderValue\>\&) | يحوّل سلسلة مُمرَّرة من الفهرس المحدد إلى نسخة من الفئة [NameValueHeaderValue](./) class. |
| static [GetNameValueListLength](./getnamevaluelistlength/)(String, int32_t, char16_t, System::SharedPtr\<ObjectCollection\<System::SharedPtr\<NameValueHeaderValue\>\>\>) | يحوّل سلسلة مُمرَّرة من الفهرس المحدد إلى مجموعة من نسخ الفئة NameValueHeaderValue-class ويُرجع طول الجزء الفرعي المُحلَّل. |
| static [GetValueLength](./getvaluelength/)(String, int32_t) | إرجاع طول القيمة من الفهرس المحدد. |
| [NameValueHeaderValue](./namevalueheadervalue/)() | ينشئ نسخة جديدة. |
| [NameValueHeaderValue](./namevalueheadervalue/)(String) | ينشئ نسخة جديدة. |
| [NameValueHeaderValue](./namevalueheadervalue/)(String, String) | ينشئ نسخة جديدة. |
| static [Parse](./parse/)(String) | يحوّل سلسلة مُمرَّرة إلى نسخة من الفئة [NameValueHeaderValue](./) class. |
| [set_Value](./set_value/)(String) | تعيين قيمة للنسخة الحالية. |
| [ToString](./tostring/)() const override | نظير طريقة C# [Object.ToString()](../../system/object/tostring/). يتيح تحويل الكائنات المخصصة إلى سلسلة. |
| static [ToString](./tostring/)(System::SharedPtr\<ObjectCollection\<System::SharedPtr\<NameValueHeaderValue\>\>\>, char16_t, bool, System::SharedPtr\<Text::StringBuilder\>) | إرجاع تمثيل نصي لمجموعة نسخ الفئة NameValueHeaderValue-class. |
| static [ToString](./tostring/)(System::SharedPtr\<ObjectCollection\<System::SharedPtr\<NameValueHeaderValue\>\>\>, char16_t, bool) | إرجاع تمثيل نصي لمجموعة نسخ الفئة NameValueHeaderValue-class. |
| static [TryParse](./tryparse/)(String, System::SharedPtr\<NameValueHeaderValue\>\&) | يحاول تحويل سلسلة مُمرَّرة إلى نسخة من الفئة [NameValueHeaderValue](./) class. |
## انظر أيضًا

* Class [ICloneable](../../system/icloneable/)
* Namespace [System::Net::Http::Headers](../)
* Library [Aspose.Font for C++](../../)
