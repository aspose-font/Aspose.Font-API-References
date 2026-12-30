---
title: "Aspose::Font::Ttf::TtfFont::GetAllGlyphIds طريقة"
linktitle: "GetAllGlyphIds"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Ttf::TtfFont::GetAllGlyphIds طريقة. يرجع مصفوفة من جميع معرفات القوالب، المتاحة في الخط. معرف القالب هو رقم فريد للقالب، يعتمد على نوع الخط. يمكن أن يكون معرف قالب TTF Font مثلاً من فئة (GlyphStringId) أو فئة (GlyphUInt32Id). دعم عنوان القالب بالاسم (string) متاح لخطوط TTF عبر تعيين جدول Post. في حالة وجود خط CFF داخل، تُستخدم هياكل CFF لعنونة القوالب بالاسم في C++."
type: docs
weight: 1700
url: /ar/cpp/aspose.font.ttf/ttffont/getallglyphids/
---
## TtfFont::GetAllGlyphIds method


يرجع مصفوفة من جميع معرفات القوالب، المتاحة في [Font](../../../aspose.font/font/). معرف القالب هو رقم فريد للقالب، يعتمد على نوع الخط. يمكن أن يكون معرف قالب TTF [Font](../../../aspose.font/font/) مثلاً من فئة ([GlyphStringId](../)) أو فئة ([GlyphUInt32Id](../)). دعم عنونة القالب بالاسم (string) متاح لخطوط TTF عبر تعيين جدول Post. في حالة وجود [Font](../../../aspose.font/font/) CFF داخل، تُستخدم هياكل CFF لعنونة القوالب بالاسم.

```cpp
System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> Aspose::Font::Ttf::TtfFont::GetAllGlyphIds() override
```


### ReturnValue

معرفات القوالب.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
