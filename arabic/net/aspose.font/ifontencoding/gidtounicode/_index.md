---
title: "IFontEncoding.GidToUnicode"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة IFontEncoding. تقوم بفك ترميز Gid إلى Unicode. معرف الحرف هو رقم فريد لحرف يعتمد على نوع الخط. على سبيل المثال معرف Type1s هو مثال لاسم حرف من فئة GlyphStringId. ومعرف TTFs هو فهرس عدد صحيح من فئة GlyphUInt32Id."
type: docs
weight: 40
url: /ar/net/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding.GidToUnicode method

يقوم بفك تشفير Gid إلى unicode. Glyph id هو رقم فريد لـglyph، يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم glyph، وهو مثال من الفئة ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) class. معرف TTF هو فهرس عدد صحيح، وهو مثال من الفئة ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) class.

```csharp
public uint GidToUnicode(GlyphId gid)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| gid | GlyphId | معرف الرمز للرمز المراد فك شفرةه. |

### قيمة الإرجاع

قيمة Unicode المتعلقة بمعرف glyph الممررة.

### انظر أيضًا

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


