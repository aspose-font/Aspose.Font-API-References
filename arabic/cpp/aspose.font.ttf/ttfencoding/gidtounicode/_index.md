---
title: "طريقة Aspose::Font::Ttf::TtfEncoding::GidToUnicode"
linktitle: "GidToUnicode"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Ttf::TtfEncoding::GidToUnicode. تقوم بفك ترميز glyph id إلى unicode. glyph id هو رقم فريد للglyph، وهو يعتمد على نوع الخط. على سبيل المثال: Type1''s id هو اسم glyph، وهو مثال على فئة (GlyphStringId). TTF''s id هو فهرس عدد صحيح، وهو مثال على فئة (GlyphUInt32Id) في C++."
type: docs
weight: 400
url: /ar/cpp/aspose.font.ttf/ttfencoding/gidtounicode/
---
## TtfEncoding::GidToUnicode method


يقوم بفك ترميز glyph id إلى unicode. glyph id هو رقم فريد للglyph، وهو يعتمد على نوع الخط. على سبيل المثال: [Type1](../../../aspose.font.type1/)'s id هو اسم glyph، وهو مثال على فئة ([GlyphStringId](../)). معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([GlyphUInt32Id](../)).

```cpp
uint32_t Aspose::Font::Ttf::TtfEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | معرف glyph للرمز المراد فك ترميزه. |

### ReturnValue

قيمة Unicode المتعلقة بـ glyph id الممررة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
