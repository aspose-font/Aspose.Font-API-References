---
title: "System::Text::DecoderFallbackBuffer فئة"
linktitle: "DecoderFallbackBuffer"
second_title: "Aspose.Font لـ C++"
description: "System::Text::DecoderFallbackBuffer فئة. يوفر مخزنًا لتنفيذ الاسترجاع. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() . لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 700
url: /ar/cpp/system.text/decoderfallbackbuffer/
---
## DecoderFallbackBuffer class


يوفر مخزنًا لتطبيق fallback. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبدًا بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class DecoderFallbackBuffer : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Fallback](./fallback/)(ArrayPtr\<uint8_t\>, int) | ينفّذ إجراء fallback الفعلي. |
| virtual [get_Remaining](./get_remaining/)() const | يحصل على عدد الأحرف المتبقية التي سيتم معالجتها. |
| virtual [GetNextChar](./getnextchar/)() | يستخرج الحرف التالي في مخزن الاسترجاع. |
| virtual [MovePrevious](./moveprevious/)() | ينقل موضع المخزن خطوة واحدة إلى الخلف إذا أمكن. |
| virtual [Reset](./reset/)() | يعيد المخزن إلى الحالة الأولية. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
