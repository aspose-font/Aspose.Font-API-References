---
title: "فئة System::Net::Http::Headers::ViaHeaderValue"
linktitle: "ViaHeaderValue"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Net::Http::Headers::ViaHeaderValue. تمثل قيمة رأس ''Via''. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء مثيل من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2600
url: /ar/cpp/system.net.http.headers/viaheadervalue/
---
## ViaHeaderValue class


تمثل قيمة رأس 'Via'. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء مثيل من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class ViaHeaderValue : public System::ICloneable
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Equals](./equals/)(System::SharedPtr\<Object\>) override | يقارن الكائنات باستخدام دلالات [Object.Equals](../../system/object/equals/) في C#. |
| [get_Comment](./get_comment/)() | يعيد التعليق من قيمة رأس 'Via'. |
| [get_ProtocolName](./get_protocolname/)() | معلومات RTTI. |
| [get_ProtocolVersion](./get_protocolversion/)() | يعيد نسخة البروتوكول من قيمة رأس 'Via'. |
| [get_ReceivedBy](./get_receivedby/)() | يعيد اسم المضيف والمنفذ الذي تم استلام الطلب أو الاستجابة من خلاله. |
| [GetHashCode](./gethashcode/)() const override | تمثيل مشابه لطريقة C# [Object.GetHashCode()](../../system/object/gethashcode/). يتيح تجزئة الكائنات المخصصة. |
| static [GetViaLength](./getvialength/)(String, int32_t, System::SharedPtr\<Object\>\&) | يقوم بتحويل السلسلة المُمرَّرة من الفهرس المحدد إلى مثيل من الفئة [ViaHeaderValue](./). |
| static [Parse](./parse/)(String) | يقوم بتحويل السلسلة المُمرَّرة إلى مثيل من الفئة [ViaHeaderValue](./). |
| [ToString](./tostring/)() const override | نظير طريقة C# [Object.ToString()](../../system/object/tostring/). يتيح تحويل الكائنات المخصصة إلى سلسلة. |
| static [TryParse](./tryparse/)(String, System::SharedPtr\<ViaHeaderValue\>\&) | يحاول تحويل السلسلة المُمرَّرة إلى مثيل من الفئة [ViaHeaderValue](./). |
| [ViaHeaderValue](./viaheadervalue/)(String, String) | ينشئ نسخة جديدة. |
| [ViaHeaderValue](./viaheadervalue/)(String, String, String) | ينشئ نسخة جديدة. |
| [ViaHeaderValue](./viaheadervalue/)(String, String, String, String) | ينشئ نسخة جديدة. |
## انظر أيضًا

* Class [ICloneable](../../system/icloneable/)
* Namespace [System::Net::Http::Headers](../)
* Library [Aspose.Font for C++](../../)
