---
title: "طريقة Aspose::Font::Cff::CffEncoding::GidToUnicode"
linktitle: "GidToUnicode"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Cff::CffEncoding::GidToUnicode. يفك تشفير Gid إلى Unicode. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. معرف حرف خط CFF يمكن أن يكون مثالًا لفئة (GlyphStringId) أو فئة (GlyphUInt32Id) في C++."
type: docs
weight: 800
url: /ar/cpp/aspose.font.cff/cffencoding/gidtounicode/
---
## CffEncoding::GidToUnicode method


يفك تشفير Gid إلى Unicode. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. معرف حرف CFF [Font](../../../aspose.font/font/) يمكن أن يكون مثالًا لفئة ([GlyphStringId](../)) أو فئة ([GlyphUInt32Id](../)).

```cpp
uint32_t Aspose::Font::Cff::CffEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | معرف glyph للرمز المراد فك ترميزه. |

### ReturnValue

قيمة Unicode المتعلقة بـ glyph id الممررة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
