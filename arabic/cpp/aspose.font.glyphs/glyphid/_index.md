---
title: "الفئة Aspose::Font::Glyphs::GlyphId"
linktitle: "GlyphId"
second_title: "Aspose.Font لـ C++"
description: "الفئة Aspose::Font::Glyphs::GlyphId. تمثّل معرّفات القوالب، المتوفرة في الخط. معرّف القالب هو رقم فريد للقالب، يعتمد على نوع الخط. على سبيل المثال: معرّف Type1 هو اسم القالب، وهو مثال من الفئة (GlyphStringId). معرّف TTF هو فهرس صحيح، وهو مثال من الفئة (GlyphUInt32Id) في C++."
type: docs
weight: 500
url: /ar/cpp/aspose.font.glyphs/glyphid/
---
## GlyphId class


تمثّل معرّفات القوالب، المتوفرة في [Font](../../aspose.font/font/). معرّف [Glyph](../glyph/) هو رقم فريد للقالب، يعتمد على نوع الخط. على سبيل المثال: معرّف [Type1](../../aspose.font.type1/) هو اسم القالب، وهو مثال من الفئة ([GlyphStringId](../glyphstringid/)). معرّف TTF هو فهرس صحيح، وهو مثال من الفئة ([GlyphUInt32Id](../glyphuint32id/)).

```cpp
class GlyphId : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [CompareTo](./compareto/)(System::SharedPtr\<GlyphId\>) |  |
| [Equals](./equals/)(System::SharedPtr\<System::Object\>) override | تُعيد true إذا لم تكن معرفات glyph الاثنين متساوية. |
| virtual [GetHashCode](./gethashcode/)() const | يعيد قيمة تجزئة (hashcode) للكائن. |
| virtual [ToGlyphStringId](./toglyphstringid/)() | تحويل افتراضي إلى [GlyphUInt32Id](../glyphuint32id/). [GlyphUInt32Id](../glyphuint32id/) يتجاوز لإرجاع المثيل. |
| virtual [ToGlyphUInt32Id](./toglyphuint32id/)() | تحويل افتراضي إلى [GlyphUInt32Id](../glyphuint32id/). [GlyphUInt32Id](../glyphuint32id/) يتجاوز لإرجاع المثيل. |
| virtual [ToString](./tostring/)() const | يعيد التمثيل النصي لمعّرف القالب. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Glyphs](../)
* Library [Aspose.Font for C++](../../)
