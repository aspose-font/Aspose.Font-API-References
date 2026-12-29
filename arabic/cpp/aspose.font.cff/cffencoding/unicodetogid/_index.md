---
title: "Aspose::Font::Cff::CffEncoding::UnicodeToGid طريقة"
linktitle: "UnicodeToGid"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Cff::CffEncoding::UnicodeToGid طريقة. تقوم بفك ترميز يونيكود وتُرجع معرف الشكل. معرف الشكل هو رقم فريد للشكل، يعتمد على نوع الخط. يمكن أن يكون معرف الشكل لخط CFF مثالًا على الفئة (GlyphStringId) أو الفئة (GlyphUInt32Id) في C++."
type: docs
weight: 900
url: /ar/cpp/aspose.font.cff/cffencoding/unicodetogid/
---
## CffEncoding::UnicodeToGid method


تفك ترميز يونيكود وتُرجع معرف الشكل. معرف الشكل هو رقم فريد للشكل، يعتمد على نوع الخط. يمكن أن يكون معرف الشكل لخط CFF مثالًا على الفئة ([GlyphStringId](../)) أو الفئة ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Cff::CffEncoding::UnicodeToGid(uint32_t unicode) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| unicode | uint32_t | Unicode للحصول على معرف الشكل. |

### ReturnValue

معرف الشكل المتعلق بـ Unicode الممرَّة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
