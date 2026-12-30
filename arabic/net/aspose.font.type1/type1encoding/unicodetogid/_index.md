---
title: "Type1Encoding.UnicodeToGid"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة Type1Encoding. تُرجع GlyphId للـ Unicode. أو notdef إذا لم يحتوي الخط على حرف للـ Unicode. Glyph id هو رقم فريد لحرف يعتمد على نوع الخط. على سبيل المثال، معرف Type1 هو اسم حرف من فئة GlyphStringId. ومعرف TTF هو فهرس عدد صحيح من فئة GlyphUInt32Id."
type: docs
weight: 60
url: /ar/net/aspose.font.type1/type1encoding/unicodetogid/
---
## Type1Encoding.UnicodeToGid method

إرجاع GlyphId للـunicode. أو notdef إذا كان الخط لا يحتوي على glyph للـunicode. Glyph id هو رقم فريد لـglyph، يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم glyph، وهو مثال من الفئة ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) class. معرف TTF هو فهرس عدد صحيح، وهو مثال من الفئة ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) class.

```csharp
public GlyphId UnicodeToGid(uint unicode)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| unicode | UInt32 | Unicode للحصول على معرف glyph. |

### قيمة الإرجاع

معرف glyph المتعلق بـ Unicode الممرر.

### انظر أيضًا

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [Type1Encoding](../)
* namespace [Aspose.Font.Type1](../../../aspose.font.type1/)
* assembly [Aspose.Font](../../../)


