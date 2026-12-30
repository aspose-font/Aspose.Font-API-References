---
title: "Aspose::Font::Cff::CffEncoding::DecodeToGid طريقة"
linktitle: "DecodeToGid"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Cff::CffEncoding::DecodeToGid طريقة. تحصل على Gid للـ charCode الممرَّر. تم تصميم هذه الطريقة لخطوط CFF CIDFonts، حيث يجب أن يكون charCode قيمة CID صالحة. معرف الشكل هو رقم فريد للشكل، يعتمد على نوع الخط. يمكن أن يكون معرف الشكل لخط CFF مثالًا على الفئة (GlyphStringId) أو الفئة (GlyphUInt32Id) في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font.cff/cffencoding/decodetogid/
---
## CffEncoding::DecodeToGid method


تحصل على Gid للـ charCode الممرَّر. تم تصميم هذه الطريقة لخطوط CFF CIDFonts، حيث يجب أن يكون charCode قيمة CID صالحة. معرف الشكل هو رقم فريد للشكل، يعتمد على نوع الخط. يمكن أن يكون معرف الشكل لخط CFF مثالًا على الفئة ([GlyphStringId](../)) أو الفئة ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Cff::CffEncoding::DecodeToGid(uint32_t charCode) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| charCode | uint32_t | رمز الحرف (CID) للحصول على معرف الشكل. |

### ReturnValue

معرف الشكل المتعلق بـ CID الممرَّر.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
