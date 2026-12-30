---
title: "طريقة Aspose::Font::IFontEncoding::UnicodeToGid"
linktitle: "UnicodeToGid"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::IFontEncoding::UnicodeToGid. تقوم بفك ترميز يونيكود وتعيد معرّف الحرف. معرّف الحرف هو رقم فريد لكل حرف، ويعتمد على نوع الخط. على سبيل المثال: معرّف Type1 هو اسم الحرف، وهو مثال على فئة (GlyphStringId). ومعرّف TTF هو فهرس عدد صحيح، وهو مثال على فئة (GlyphUInt32Id) في C++."
type: docs
weight: 500
url: /ar/cpp/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding::UnicodeToGid method


يفك ترميز يونيكود ويعيد معرّف الحرف. معرّف الحرف هو رقم فريد لكل حرف، ويعتمد على نوع الخط. على سبيل المثال: معرّف [Type1](../../../aspose.font.type1/) هو اسم الحرف، وهو مثال على فئة ([GlyphStringId](../)). ومعرّف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([GlyphUInt32Id](../)).

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::UnicodeToGid(uint32_t unicode)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| unicode | uint32_t | Unicode للحصول على معرف الشكل. |

### ReturnValue

معرف الشكل المتعلق بـ Unicode الممرَّة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
