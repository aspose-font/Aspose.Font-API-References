---
title: "طريقة Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById"
linktitle: "GetGlyphById"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById. تُرجع الحرف وفقًا لمعرّف الحرف. معرّف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. GlyphId - كائن مشتق. على سبيل المثال: معرف Type1''s هو اسم حرف، وهو مثال من الفئة (GlyphStringId). معرف TTF''s هو فهرس عدد صحيح، وهو مثال من الفئة (GlyphUInt32Id) في C++."
type: docs
weight: 300
url: /ar/cpp/aspose.font.glyphs/iglyphaccessor/getglyphbyid/
---
## IGlyphAccessor::GetGlyphById method


تُرجع الحرف وفقًا لمعرّف الحرف. معرّف [Glyph](../../glyph/) هو رقم فريد لحرف، يعتمد على نوع الخط. [GlyphId](../../glyphid/) - كائن مشتق. على سبيل المثال: معرف [Type1](../../../aspose.font.type1/)'s هو اسم حرف، وهو مثال من الفئة ([GlyphStringId](../../glyphstringid/)). معرف TTF هو فهرس عدد صحيح، وهو مثال من الفئة ([GlyphUInt32Id](../../glyphuint32id/)).

```cpp
virtual System::SharedPtr<Glyph> Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById(const System::SharedPtr<GlyphId> &id)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| id | const System::SharedPtr\<GlyphId\>\& | معرّف الحرف. |

### ReturnValue

[Glyph](../../glyph/)

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../glyph/)
* Class [GlyphId](../../glyphid/)
* Class [IGlyphAccessor](../)
* Namespace [Aspose::Font::Glyphs](../../)
* Library [Aspose.Font for C++](../../../)
