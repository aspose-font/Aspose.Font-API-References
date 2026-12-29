---
title: "طريقة Aspose::Font::Type1::Type1Encoding::UnicodeToGid"
linktitle: "UnicodeToGid"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Type1::Type1Encoding::UnicodeToGid. تُرجع GlyphId للـ Unicode. أو notdef إذا كان الخط لا يحتوي على شكل للـ Unicode. معرف الشكل هو رقم فريد لشكل، يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم الشكل، وهو مثال على الفئة (GlyphStringId). معرف TTF هو فهرس عدد صحيح، وهو مثال على الفئة (GlyphUInt32Id) في C++."
type: docs
weight: 600
url: /ar/cpp/aspose.font.type1/type1encoding/unicodetogid/
---
## Type1Encoding::UnicodeToGid method


تُرجع GlyphId للـ Unicode. أو notdef إذا كان الخط لا يحتوي على شكل للـ Unicode. معرف الشكل هو رقم فريد لشكل، يعتمد على نوع الخط. على سبيل المثال: معرف [Type1](../../) هو اسم الشكل، وهو مثال على الفئة ([GlyphStringId](../)). معرف TTF هو فهرس عدد صحيح، وهو مثال على الفئة ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Type1::Type1Encoding::UnicodeToGid(uint32_t unicode) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| unicode | uint32_t | Unicode للحصول على معرف الشكل. |

### ReturnValue

معرف الشكل المتعلق بـ Unicode الممرَّة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Type1Encoding](../)
* Namespace [Aspose::Font::Type1](../../)
* Library [Aspose.Font for C++](../../../)
