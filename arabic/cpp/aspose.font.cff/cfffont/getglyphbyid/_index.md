---
title: "Aspose::Font::Cff::CffFont::GetGlyphById طريقة"
linktitle: "GetGlyphById"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Cff::CffFont::GetGlyphById طريقة. يعيد الحرف بناءً على معرف الحرف. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. يمكن أن يكون معرف حرف CFF Font مثالًا على فئة (GlyphStringId) أو فئة (GlyphUInt32Id) في C++."
type: docs
weight: 1800
url: /ar/cpp/aspose.font.cff/cfffont/getglyphbyid/
---
## CffFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


يعيد الحرف بناءً على معرف الحرف. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. يمكن أن يكون معرف حرف CFF [Font](../../../aspose.font/font/) مثالًا على فئة ([GlyphStringId](../)) أو فئة ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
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
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
## CffFont::GetGlyphById(const System::String\&) method


يرجع الرمز حسب اسم الرمز.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const System::String &glyphName)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| glyphName | const System::String\& | اسم الحرف. |

### ReturnValue

الرمز.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
## CffFont::GetGlyphById(const uint32_t\&) method


يرجع الحرف حسب معرف الحرف.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const uint32_t &id)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| id | const uint32_t\& | معرف الحرف. |

### ReturnValue

الرمز.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
