---
title: "طريقة Aspose::Font::Type1::Type1Encoding::GidToUnicode"
linktitle: "GidToUnicode"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Type1::Type1Encoding::GidToUnicode. يحول Gid إلى Unicode. معرف الشكل هو رقم فريد لشكل، يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم الشكل، وهو مثال على الفئة (GlyphStringId). معرف TTF هو فهرس عدد صحيح، وهو مثال على الفئة (GlyphUInt32Id) في C++."
type: docs
weight: 500
url: /ar/cpp/aspose.font.type1/type1encoding/gidtounicode/
---
## Type1Encoding::GidToUnicode method


يحول Gid إلى Unicode. معرف الشكل هو رقم فريد لشكل، يعتمد على نوع الخط. على سبيل المثال: معرف [Type1](../../) هو اسم الشكل، وهو مثال على الفئة ([GlyphStringId](../)). معرف TTF هو فهرس عدد صحيح، وهو مثال على الفئة ([GlyphUInt32Id](../)).

```cpp
uint32_t Aspose::Font::Type1::Type1Encoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | معرف glyph للرمز المراد فك ترميزه. |

### ReturnValue

قيمة Unicode المتعلقة بـ glyph id الممررة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Type1Encoding](../)
* Namespace [Aspose::Font::Type1](../../)
* Library [Aspose.Font for C++](../../../)
