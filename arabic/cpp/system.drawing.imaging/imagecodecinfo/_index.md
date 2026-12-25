---
title: "الفئة System::Drawing::Imaging::ImageCodecInfo"
linktitle: "ImageCodecInfo"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::Drawing::Imaging::ImageCodecInfo. توفر معلومات حول برنامج ترميز الصور. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1000
url: /ar/cpp/system.drawing.imaging/imagecodecinfo/
---
## ImageCodecInfo class


توفر معلومات حول برنامج ترميز الصور. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبدًا بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class ImageCodecInfo : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_FormatID](./get_formatid/)() const | يرجع GUID مرتبط بتنسيق برنامج الترميز الذي يمثله الكائن الحالي. |
| [get_MimeType](./get_mimetype/)() | يرجع نوع امتدادات الإنترنت المتعددة الأغراض (MIME) لبرنامج الترميز الذي يمثله الكائن الحالي. |
| static [GetImageDecoders](./getimagedecoders/)() | يرجع مصفوفة من كائنات [ImageCodecInfo](./) التي تمثل محولات فك ترميز الصور المدعومة. |
| static [GetImageEncoders](./getimageencoders/)() | يرجع مصفوفة من كائنات [ImageCodecInfo](./) التي تمثل محولات ترميز الصور المدعومة. |
| [set_FormatID](./set_formatid/)(const Guid\&) | يضبط GUID مرتبط بتنسيق برنامج الترميز الذي يمثله الكائن الحالي. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Drawing::Imaging](../)
* Library [Aspose.Font for C++](../../)
