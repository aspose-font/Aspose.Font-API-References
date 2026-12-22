---
title: "طريقة Aspose::Font::Font::GetGlyphById"
linktitle: "GetGlyphById"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Font::GetGlyphById. تُرجع glyph حسب معرف glyph. معرف glyph هو رقم فريد للglyph، يعتمد على نوع الخط. GlyphId - كائن مشتق. على سبيل المثال: معرف Type1 هو اسم glyph، وهو مثال على فئة (GlyphStringId). معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة (GlyphUInt32Id) في C++."
type: docs
weight: 1700
url: /ar/cpp/aspose.font/font/getglyphbyid/
---
## Font::GetGlyphById method


تُرجع glyph حسب معرف glyph. معرف glyph هو رقم فريد للglyph، يعتمد على نوع الخط. GlyphId - كائن مشتق. على سبيل المثال: معرف [Type1](../../../aspose.font.type1/) هو اسم glyph، وهو مثال على فئة ([GlyphStringId](../)). معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Font::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override=0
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
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
