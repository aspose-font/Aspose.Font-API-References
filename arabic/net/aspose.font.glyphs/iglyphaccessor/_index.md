---
title: "الواجهة IGlyphAccessor"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "واجهة Aspose.Font.Glyphs.IGlyphAccessor. تحدد الوظيفة لاسترجاع معرفات الحروف المحددة والحروف."
type: docs
weight: 500
url: /ar/net/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor interface

يحدد الوظيفة لاسترجاع معرّفات الحروف المحددة والحروف.

```csharp
public interface IGlyphAccessor
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [GlyphIdType](../../aspose.font.glyphs/iglyphaccessor/glyphidtype/) { get; } | مواصفات نوع معرف الحرف. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [GetAllGlyphIds](../../aspose.font.glyphs/iglyphaccessor/getallglyphids/)() | يعيد جميع معرفات الحروف المتاحة في الخط. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم حرف، وهو مثال على فئة ([`GlyphStringId`](../glyphstringid/)). معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphById](../../aspose.font.glyphs/iglyphaccessor/getglyphbyid/)(GlyphId) | يعيد الحرف وفق معرف الحرف. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. GlyphId - كائن مشتق. على سبيل المثال: معرف Type1 هو اسم حرف، وهو مثال على فئة ([`GlyphStringId`](../glyphstringid/)). معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphsForText](../../aspose.font.glyphs/iglyphaccessor/getglyphsfortext/)(string) | احصل على تمثيل glyphs للنص. |

### انظر أيضًا

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


