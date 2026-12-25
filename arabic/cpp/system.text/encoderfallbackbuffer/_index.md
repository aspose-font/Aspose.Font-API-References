---
title: "فئة System::Text::EncoderFallbackBuffer"
linktitle: "EncoderFallbackBuffer"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Text::EncoderFallbackBuffer. توفر مخزنًا لتطبيق fallback. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1400
url: /ar/cpp/system.text/encoderfallbackbuffer/
---
## EncoderFallbackBuffer class


يوفر مخزنًا لتطبيق fallback. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبدًا بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class EncoderFallbackBuffer : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Fallback](./fallback/)(char_t, int) | ينفّذ إجراء fallback الفعلي. |
| virtual [Fallback](./fallback/)(char_t, char_t, int) | ينفّذ إجراء fallback الفعلي. |
| virtual [get_Remaining](./get_remaining/)() const | يحصل على عدد الأحرف المتبقية التي سيتم معالجتها. |
| virtual [GetNextChar](./getnextchar/)() | يستخرج الحرف التالي في مخزن الاسترجاع. |
| virtual [MovePrevious](./moveprevious/)() | ينقل موضع المخزن خطوة واحدة إلى الخلف إذا أمكن. |
| virtual [Reset](./reset/)() | يعيد المخزن إلى الحالة الأولية. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
