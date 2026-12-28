---
title: "الفئة GlyphId"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.Glyphs.GlyphId. تمثّل معرّفات glyph المتوفرة في الخط. معرّف glyph هو رقم فريد لشكل يعتمد على نوع الخط. على سبيل المثال، معرّف Type1s هو اسم شكل من فئة GlyphStringId. معرّف TTFs هو فهرس int من فئة GlyphUInt32Id."
type: docs
weight: 440
url: /ar/net/aspose.font.glyphs/glyphid/
---
## GlyphId class

تمثّل معرّفات glyph المتوفرة في الخط. معرّف glyph هو رقم فريد لشكل يعتمد على نوع الخط. على سبيل المثال: معرّف Type1 هو اسم شكل، وهو مثال من الفئة ([`GlyphStringId`](../glyphstringid/)) class. معرّف TTF هو فهرس int، وهو مثال من الفئة ([`GlyphUInt32Id`](../glyphuint32id/)) class.

```csharp
public abstract class GlyphId
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| override [Equals](../../aspose.font.glyphs/glyphid/equals/)(object) | يعيد true إذا كان معرّفا glyph غير متساويين. |
| abstract [GetHashCode](../../aspose.font.glyphs/glyphid/gethashcode/)() | يعيد hashcode للكائن. |
| virtual [ToGlyphStringId](../../aspose.font.glyphs/glyphid/toglyphstringid/)() | تحويل افتراضي إلى GlyphUInt32Id. GlyphUInt32Id يتجاوز لإرجاع المثيل. |
| virtual [ToGlyphUInt32Id](../../aspose.font.glyphs/glyphid/toglyphuint32id/)() | تحويل افتراضي إلى GlyphUInt32Id. GlyphUInt32Id يتجاوز لإرجاع المثيل. |
| abstract [ToString](../../aspose.font.glyphs/glyphid/tostring/)() | يعيد تمثيل string لمعرّف glyph. |
| [operator ==](../../aspose.font.glyphs/glyphid/op_equality/) | يعيد true إذا كان معرّفا glyph متساويين. |
| [operator !=](../../aspose.font.glyphs/glyphid/op_inequality/) | يعيد true إذا كان معرّفا glyph غير متساويين. |

### انظر أيضًا

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


