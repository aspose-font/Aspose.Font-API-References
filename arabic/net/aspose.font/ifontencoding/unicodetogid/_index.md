---
title: "IFontEncoding.UnicodeToGid"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة IFontEncoding. تقوم بفك ترميز Unicode وتُرجع معرف الحرف. معرف الحرف هو رقم فريد لحرف يعتمد على نوع الخط. على سبيل المثال معرف Type1s هو مثال لاسم حرف من فئة GlyphStringId. ومعرف TTFs هو فهرس عدد صحيح من فئة GlyphUInt32Id."
type: docs
weight: 50
url: /ar/net/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding.UnicodeToGid method

يفك تشفير Unicode ويعيد معرف الحرف. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم الحرف، مثال على فئة ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)). معرف TTF هو فهرس عدد صحيح، مثال على فئة ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)).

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
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


