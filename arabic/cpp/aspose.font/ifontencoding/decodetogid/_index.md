---
title: "طريقة Aspose::Font::IFontEncoding::DecodeToGid"
linktitle: "DecodeToGid"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::IFontEncoding::DecodeToGid. تقوم بفك ترميز رمز حرف وتعيد معرّف الحرف. معرّف الحرف هو رقم فريد لكل حرف، ويعتمد على نوع الخط. على سبيل المثال: معرّف Type1 هو اسم الحرف، وهو مثال على فئة (GlyphStringId). ومعرّف TTF هو فهرس عدد صحيح، وهو مثال على فئة (GlyphUInt32Id). ملاحظة: رمز الحرف ليس بالضرورة يونيكود. رمز الحرف هو فهرس حرف في \\\"جدول\\\" ترميز الخط في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding::DecodeToGid method


يفك ترميز رمز حرف ويعيد معرّف الحرف. معرّف الحرف هو رقم فريد لكل حرف، ويعتمد على نوع الخط. على سبيل المثال: معرّف [Type1](../../../aspose.font.type1/) هو اسم الحرف، وهو مثال على فئة ([GlyphStringId](../)). ومعرّف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([GlyphUInt32Id](../)). ملاحظة: رمز الحرف ليس بالضرورة يونيكود. رمز الحرف هو فهرس حرف في ترميز [Font](../../font/) \"الجدول\".

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::DecodeToGid(uint32_t charCode)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| charCode | uint32_t | رمز الحرف للحصول على معرف الشكل. |

### ReturnValue

معرف الشكل المتعلق بـ charCode الممرَّر.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
