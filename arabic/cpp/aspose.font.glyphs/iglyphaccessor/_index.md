---
title: "Aspose::Font::Glyphs::IGlyphAccessor class"
linktitle: "IGlyphAccessor"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Glyphs::IGlyphAccessor class. يحدد الوظيفة لاسترجاع معرفات الحروف المحددة والحروف في C++."
type: docs
weight: 1000
url: /ar/cpp/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor class


يحدد الوظيفة لاسترجاع معرفات الحروف المحددة والحروف.

```cpp
class IGlyphAccessor : public virtual System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [get_GlyphIdType](./get_glyphidtype/)() | تحديد نوع معرف [Glyph](../glyph/). |
| virtual [GetAllGlyphIds](./getallglyphids/)() | يرجع جميع معرفات الحروف المتاحة في [Font](../../aspose.font/font/). معرف [Glyph](../glyph/) هو رقم فريد لحرف، يعتمد على نوع الخط. على سبيل المثال: معرف [Type1](../../aspose.font.type1/) هو اسم حرف، وهو مثال على فئة ([GlyphStringId](../glyphstringid/)). معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([GlyphUInt32Id](../glyphuint32id/)). |
| virtual [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<GlyphId\>\&) | يرجع الحرف حسب معرف الحرف. معرف [Glyph](../glyph/) هو رقم فريد لحرف، يعتمد على نوع الخط. [GlyphId](../glyphid/) - كائن مشتق. على سبيل المثال: معرف [Type1](../../aspose.font.type1/) هو اسم حرف، وهو مثال على فئة ([GlyphStringId](../glyphstringid/)). معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([GlyphUInt32Id](../glyphuint32id/)). |
| virtual [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) | احصل على تمثيل الحروف للنص. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Glyphs](../)
* Library [Aspose.Font for C++](../../)
