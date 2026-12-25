---
title: "System::IO::StringWriter فئة"
linktitle: "StringWriter"
second_title: "Aspose.Font لـ C++"
description: "System::IO::StringWriter فئة. تنفّذ TextWriter الذي يكتب المعلومات إلى سلسلة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغّل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2500
url: /ar/cpp/system.io/stringwriter/
---
## StringWriter class


ينفّذ [TextWriter](../textwriter/) الذي يكتب المعلومات إلى سلسلة. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبدًا بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغّل new، لأن ذلك سيتسبب في أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class StringWriter : public System::IO::TextWriter
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Encoding](./get_encoding/)() override | يعيد الترميز المستخدم حاليًا. |
| virtual [GetStringBuilder](./getstringbuilder/)() | يعيد StringBuilder المستخدم حاليًا. |
| [StringWriter](./stringwriter/)(const System::SharedPtr\<Text::StringBuilder\>\&, const IFormatProviderPtr\&) | ينشئ مثيلًا جديدًا من [StringWriter](./) باستخدام StringBuilder المحدد و[IFormatProvider](../../system/iformatprovider/). |
| [StringWriter](./stringwriter/)(const System::SharedPtr\<Text::StringBuilder\>\&) | ينشئ مثيلًا جديدًا من [StringWriter](./) باستخدام StringBuilder المحدد و[IFormatProvider](../../system/iformatprovider/) من الثقافة الحالية. |
| [StringWriter](./stringwriter/)(const IFormatProviderPtr\&) | ينشئ مثيلًا جديدًا من [StringWriter](./) باستخدام [IFormatProvider](../../system/iformatprovider/) المحدد. |
| [StringWriter](./stringwriter/)() | ينشئ مثيلاً جديدًا من [StringWriter](./) باستخدام [IFormatProvider](../../system/iformatprovider/) من الثقافة الحالية. |
| [ToString](./tostring/)() const override | يرجع السلسلة الأساسية. |
| [Write](./write/)(char_t) override | يكتب الحرف المحدد إلى الدفق. |
| [Write](./write/)(const ArrayPtr\<char_t\>\&, int32_t, int32_t) override | يكتب النطاق الفرعي المحدد من الأحرف من مصفوفة الأحرف المحددة إلى الدفق. |
| [Write](./write/)(const String\&) override | يكتب السلسلة المحددة إلى الدفق. |
## انظر أيضًا

* Class [TextWriter](../textwriter/)
* Namespace [System::IO](../)
* Library [Aspose.Font for C++](../../)
