---
title: "فئة System::Text::Decoder"
linktitle: "Decoder"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Text::Decoder. تُغلف عملية فك ترميز تسلسل البايتات إلى تسلسل الأحرف. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء تشغيلية و/أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 300
url: /ar/cpp/system.text/decoder/
---
## Decoder class


تُغلف عملية فك ترميز تسلسل البايتات إلى تسلسل الأحرف. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء تشغيلية و/أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class Decoder : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [Convert](./convert/)(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<char_t\>, int, int, bool, int\&, int\&, bool\&) | يحوّل البايتات إلى أحرف. |
| virtual [Convert](./convert/)(const uint8_t *, int, char_t *, int, bool, int\&, int\&, bool\&) | يحوّل البايتات إلى أحرف. |
| [get_Fallback](./get_fallback/)() const | يحصل على آلية احتياطية لمعالجة الأخطاء. |
| [get_FallbackBuffer](./get_fallbackbuffer/)() const | يحصل على مخزن الاحتياطي. |
| virtual [GetCharCount](./getcharcount/)(ArrayPtr\<uint8_t\>, int, int) | يحصل على عدد الأحرف المطلوبة لفك ترميز مخزن مؤقت. |
| virtual [GetCharCount](./getcharcount/)(ArrayPtr\<uint8_t\>, int, int, bool) | يحصل على عدد الأحرف المطلوبة لفك ترميز مخزن مؤقت. |
| virtual [GetCharCount](./getcharcount/)(const uint8_t *, int, bool) | يحصل على عدد الأحرف المطلوبة لفك ترميز مخزن مؤقت. |
| virtual [GetChars](./getchars/)(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<char_t\>, int) | احصل على الأحرف الناتجة عن فك ترميز مخزن مؤقت. |
| virtual [GetChars](./getchars/)(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<char_t\>, int, bool) | احصل على الأحرف الناتجة عن فك ترميز مخزن مؤقت. |
| virtual [GetChars](./getchars/)(const uint8_t *, int, char_t *, int, bool) | احصل على الأحرف الناتجة عن فك ترميز مخزن مؤقت. |
| virtual [Reset](./reset/)() | ينظف الحالة الداخلية للمفكك. |
| [set_Fallback](./set_fallback/)(const DecoderFallbackPtr\&) | يضبط آلية الاحتياطي لمعالجة الأخطاء. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
