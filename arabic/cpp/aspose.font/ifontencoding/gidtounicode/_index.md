---
title: "Aspose::Font::IFontEncoding::GidToUnicode طريقة"
linktitle: "GidToUnicode"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::IFontEncoding::GidToUnicode طريقة. يقوم بفك تشفير Gid إلى Unicode. Glyph id هو رقم فريد لحرف، يعتمد على نوع الخط. على سبيل المثال: Type1''s id هو اسم حرف، مثال على فئة (GlyphStringId). TTF''s id هو فهرس عدد صحيح، مثال على فئة (GlyphUInt32Id) في C++."
type: docs
weight: 400
url: /ar/cpp/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding::GidToUnicode method


يقوم بفك تشفير Gid إلى Unicode. Glyph id هو رقم فريد لحرف، يعتمد على نوع الخط. على سبيل المثال: [Type1](../../../aspose.font.type1/)'s id هو اسم حرف، مثال على فئة ([GlyphStringId](../)) . TTF's id هو فهرس عدد صحيح، مثال على فئة ([GlyphUInt32Id](../)) .

```cpp
virtual uint32_t Aspose::Font::IFontEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | معرف glyph للرمز المراد فك ترميزه. |

### ReturnValue

قيمة Unicode المتعلقة بـ glyph id الممررة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
