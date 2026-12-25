---
title: "Aspose::Font::Ttf::TtfEncoding class"
linktitle: "TtfEncoding"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Ttf::TtfEncoding class. يمثل ترميز خط TTF في C++."
type: docs
weight: 400
url: /ar/cpp/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class


يمثل ترميز خط TTF [Font](../../aspose.font/font/).

```cpp
class TtfEncoding : public Aspose::Font::IFontEncoding
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | تنفيذ DecodeToGlyphId لخط TTF [Font](../../aspose.font/font/) يجد جدول Unicode ويعيد معرف الحرف للحرف Unicode. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. على سبيل المثال: معرف [Type1](../../aspose.font.type1/) هو اسم حرف، مثال على فئة ([GlyphStringId](../)). معرف TTF هو فهرس عدد صحيح، مثال على فئة ([GlyphUInt32Id](../)). |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | الإصدار المعلم يسمح باستخدام جدول CMap محدد (ليس Unicode). |
| [Encode](./encode/)(uint32_t, uint32_t) override | يقوم بترميز الحرف. بالنسبة لخطوط TTF يكون رمز الحرف هو Unicode. |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | يفك ترميز معرف الحرف إلى Unicode. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. على سبيل المثال: معرف [Type1](../../aspose.font.type1/) هو اسم حرف، مثال على فئة ([GlyphStringId](../)). معرف TTF هو فهرس عدد صحيح، مثال على فئة ([GlyphUInt32Id](../)). |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | يفك ترميز Unicode ويعيد معرف الحرف. |
## انظر أيضًا

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
