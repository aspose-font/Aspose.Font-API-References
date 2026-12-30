---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphById طريقة"
linktitle: "GetGlyphById"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphById طريقة. يرجع الرمز حسب معرف الرمز. معرف الرمز هو رقم فريد للرمز، يعتمد على نوع الخط. يمكن أن يكون معرف رمز الخط TTF مثالًا على الفئة (GlyphStringId) أو الفئة (GlyphUInt32Id). دعم عنوان الرمز (string) بالاسم متاح لخطوط TTF عبر تخطيط جدول Post. في حالة وجود خط CFF داخل، تُستخدم هياكل CFF لتوجيه الرموز حسب الاسم في C++."
type: docs
weight: 1800
url: /ar/cpp/aspose.font.ttf/ttffont/getglyphbyid/
---
## TtfFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


يرجع الرمز حسب معرف الرمز. معرف الرمز هو رقم فريد للرمز، يعتمد على نوع الخط. يمكن أن يكون معرف رمز TTF [Font](../../../aspose.font/font/) مثالًا على الفئة ([GlyphStringId](../)) أو الفئة ([GlyphUInt32Id](../)). دعم عنوان الرمز (string) بالاسم متاح لخطوط TTF عبر تخطيط جدول Post. في حالة وجود [Font](../../../aspose.font/font/) CFF داخل، تُستخدم هياكل CFF لتوجيه الرموز حسب الاسم.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | معرف الحرف. |

### ReturnValue

الرمز.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const System::String\&) method


يرجع الرمز حسب اسم الرمز. دعم عنوان الرمز (string) بالاسم متاح لخطوط TTF عبر تخطيط جدول Post. في حالة وجود [Font](../../../aspose.font/font/) CFF داخل، تُستخدم هياكل CFF لتوجيه الرموز حسب الاسم.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::String &glyphName)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| glyphName | const System::String\& | معرف سلسلة الرمز. |

### ReturnValue

الرمز.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const uint32_t\&) method


يرجع الحرف حسب معرف الحرف.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const uint32_t &id)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| id | const uint32_t\& | فهرس الحرف. |

### ReturnValue

الرمز.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
