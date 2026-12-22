---
title: "Aspose::Font::Ttf::TtfEncoding::DecodeToGid method"
linktitle: "DecodeToGid"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Ttf::TtfEncoding::DecodeToGid method. تنفيذ DecodeToGlyphId لخط TTF''s يجد جدول Unicode ويعيد معرف الشكل لحرف Unicode. معرف الشكل هو رقم فريد لشكل، يعتمد على نوع الخط. على سبيل المثال: معرف Type1''s هو اسم الشكل، وهو مثال على الفئة (GlyphStringId) class. معرف TTF''s هو فهرس عدد صحيح، وهو مثال على الفئة (GlyphUInt32Id) class في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.ttf/ttfencoding/decodetogid/
---
## TtfEncoding::DecodeToGid method


TTF [Font](../../../aspose.font/font/)'s تنفيذ DecodeToGlyphId يجد جدول Unicode ويعيد معرف الشكل لحرف Unicode. معرف الشكل هو رقم فريد لشكل، يعتمد على نوع الخط. على سبيل المثال: معرف [Type1](../../../aspose.font.type1/)'s هو اسم الشكل، وهو مثال على الفئة ([GlyphStringId](../)) class. معرف TTF هو فهرس عدد صحيح، وهو مثال على الفئة ([GlyphUInt32Id](../)) class.

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Ttf::TtfEncoding::DecodeToGid(uint32_t unicode) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| unicode | uint32_t | رمز الحرف للحصول على معرف الشكل. |

### ReturnValue

معرف الشكل المتعلق برمز الحرف الممرَّر.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
