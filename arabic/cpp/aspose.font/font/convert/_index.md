---
title: "طريقة Aspose::Font::Font::Convert"
linktitle: "تحويل"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Font::Convert. يحول الخط إلى تنسيق آخر في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font/font/convert/
---
## Font::Convert(Aspose::Font::FontType) method


يحول [Font](../) إلى تنسيق آخر.

```cpp
System::SharedPtr<Font> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType) override=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | نوع تنسيق [Font](../) للتحويل إليه. |

### ReturnValue

[Font](../) converted into new format.
## ملاحظات


ملاحظة: أنواع خطوط TTF و CFF مدعومة الآن فقط.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


يقوم بتحويل الخط إلى تنسيق آخر باستخدام خيارات التحويل المحددة.

```cpp
virtual System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Font::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | نوع تنسيق [Font](../) للتحويل إليه. |
| خيارات | System::SharedPtr\<Conversion::ConversionOptions\> | الخيارات التي تتحكم في عملية التحويل. |

### ReturnValue

نتيجة التحويل التي تحتوي على الخط المحوّل ومعلومات إضافية خاصة بالتحويل، إذا كانت متوفرة.
## ملاحظات


ملاحظة: أنواع خطوط TTF و CFF مدعومة الآن فقط.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
