---
title: "فئة Aspose::Font::Cff::CffEncoding"
linktitle: "CffEncoding"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::Cff::CffEncoding. تمثّل ترميز خط CFF في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.cff/cffencoding/
---
## CffEncoding class


تمثّل ترميز [Font](../../aspose.font/font/) CFF.

```cpp
class CffEncoding : public Aspose::Font::IFontEncoding,
                    public Aspose::Font::ISupportsNameAddressing
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | يحصل على Gid لرمز الحرف (charCode) الممرَّر. تم تصميم هذه الطريقة لخطوط CFF CIDFonts، حيث يجب أن يكون charCode قيمة CID صالحة. معرف الشكل (Glyph id) هو رقم فريد للشكل، يعتمد على نوع الخط. يمكن أن يكون معرف الشكل في CFF [Font](../../aspose.font/font/) مثالًا على فئة ([GlyphStringId](../)) أو فئة ([GlyphUInt32Id](../)). |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | طريقة فك الترميز المعلمة. غير مدعومة لنوع CFF [Font](../../aspose.font/font/). |
| [Encode](./encode/)(uint32_t, uint32_t) override | يقوم بترميز الشكل. غير مدعومة لأنواع CFF [Font](../../aspose.font/font/). |
| [GetNameToCharCodeIndex](./getnametocharcodeindex/)() override | يرجع خريطة الترميز من الاسم إلى رمز الحرف. ملاحظة: رمز الحرف ليس يونيكود. رمز الحرف هو فهرس حرف في \"جدول\" ترميز [Font](../../aspose.font/font/). |
| [GetNameToGidIndex](./getnametogidindex/)() | يرجع خريطة الترميز من الاسم إلى رمز الحرف. ملاحظة: رمز الحرف ليس يونيكود. رمز الحرف هو فهرس حرف في \"جدول\" ترميز [Font](../../aspose.font/font/). |
| [GetNameToSidIndex](./getnametosidindex/)() | يرجع خريطة الترميز من الاسم إلى رمز الحرف. ملاحظة: رمز الحرف ليس يونيكود. رمز الحرف هو فهرس حرف في \"جدول\" ترميز [Font](../../aspose.font/font/). |
| [GetSidName](./getsidname/)(int32_t) | يحصل على الاسم للمعرف SID المحدد. |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | يفكّ شفرة Gid إلى يونيكود. معرف الشكل هو رقم فريد للشكل، يعتمد على نوع الخط. يمكن أن يكون معرف الشكل في CFF [Font](../../aspose.font/font/) مثالًا على فئة ([GlyphStringId](../)) أو فئة ([GlyphUInt32Id](../)). |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | يفكّ شفرة يونيكود ويعيد معرف الشكل. معرف الشكل هو رقم فريد للشكل، يعتمد على نوع الخط. يمكن أن يكون معرف الشكل في CFF [Font](../../aspose.font/font/) مثالًا على فئة ([GlyphStringId](../)) أو فئة ([GlyphUInt32Id](../)). |
## انظر أيضًا

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Class [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* Namespace [Aspose::Font::Cff](../)
* Library [Aspose.Font for C++](../../)
