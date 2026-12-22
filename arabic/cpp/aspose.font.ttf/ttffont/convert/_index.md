---
title: "Aspose::Font::Ttf::TtfFont::Convert method"
linktitle: "تحويل"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Ttf::TtfFont::Convert method. يحول الخط إلى تنسيق آخر في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.ttf/ttffont/convert/
---
## TtfFont::Convert(Aspose::Font::FontType) method


يقوم بتحويل [Font](../../../aspose.font/font/) إلى تنسيق آخر.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | نوع تنسيق [Font](../../../aspose.font/font/) للتحويل إليه. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## ملاحظات


ملاحظة: أنواع خطوط TTF و CFF مدعومة الآن فقط.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) method


يقوم بتحويل [Font](../../../aspose.font/font/) إلى تنسيق آخر مع مجموعة أحرف محدودة.

```cpp
System::SharedPtr<Font> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | نوع تنسيق [Font](../../../aspose.font/font/) للتحويل إليه. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | مجموعة من رموز الأحرف التي تحدد أي glyphs تُدرج في الخط الناتج. مرّر null لتحويل الخط دون تقييد مجموعة glyphs. |

### ReturnValue

[Font](../../../aspose.font/font/) converted into new format.
## ملاحظات


ملاحظة: أنواع خطوط TTF و CFF مدعومة الآن فقط.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) method


يقوم بتحويل الخط إلى تنسيق آخر مع مجموعة أحرف محدودة باستخدام خيارات التحويل المحددة.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, const System::SharedPtr<System::Collections::Generic::ICollection<uint32_t>> &limitingCharacterSet, const System::SharedPtr<Conversion::ConversionOptions> &options)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | نوع تنسيق [Font](../../../aspose.font/font/) للتحويل إليه. |
| limitingCharacterSet | const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\& | مجموعة من رموز الأحرف التي تحدد أي glyphs تُدرج في الخط الناتج. مرّر null لتحويل الخط دون تقييد مجموعة glyphs. |
| خيارات | const System::SharedPtr\<Conversion::ConversionOptions\>\& | الخيارات التي تتحكم في عملية التحويل. |

### ReturnValue

نتيجة التحويل التي تحتوي على الخط المحوّل ومعلومات إضافية خاصة بالتحويل، إذا كانت متوفرة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ICollection](../../../system.collections.generic/icollection/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::Convert(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) method


يقوم بتحويل الخط إلى تنسيق آخر باستخدام خيارات التحويل المحددة.

```cpp
System::SharedPtr<Conversion::FontConversionResult> Aspose::Font::Ttf::TtfFont::Convert(Aspose::Font::FontType fontType, System::SharedPtr<Conversion::ConversionOptions> options) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | نوع تنسيق [Font](../../../aspose.font/font/) للتحويل إليه. |
| خيارات | System::SharedPtr\<Conversion::ConversionOptions\> | الخيارات التي تتحكم في عملية التحويل. |

### ReturnValue

نتيجة التحويل التي تحتوي على الخط المحوّل ومعلومات إضافية خاصة بالتحويل، إذا كانت متوفرة.
## ملاحظات


ملاحظة: أنواع خطوط TTF و CFF مدعومة الآن فقط.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* Enum [FontType](../../../aspose.font/fonttype/)
* Class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
