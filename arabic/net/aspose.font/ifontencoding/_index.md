---
title: "واجهة IFontEncoding"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "واجهة Aspose.Font.IFontEncoding. تعرف واجهة لترميز الخط."
type: docs
weight: 530
url: /ar/net/aspose.font/ifontencoding/
---
## IFontEncoding interface

يحدد واجهة لتشفير الخط.

```csharp
public interface IFontEncoding
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| [DecodeToGid](../../aspose.font/ifontencoding/decodetogid/)(uint) | يفك تشفير رمز حرف ويعيد معرف الحرف (glyph id). معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم الحرف، وهو مثال على فئة ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) class. معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) class. ملاحظة: رمز الحرف ليس بالضرورة يونيكود. رمز الحرف هو فهرس حرف في "جدول" ترميز الخط. |
| [DecodeToGidParameterized](../../aspose.font/ifontencoding/decodetogidparameterized/)(IEncodingParameters, uint) | طريقة فك تشفير معلمة. بعض أنواع الخطوط يمكن أن تحتوي على خوارزميات/خرائط ترميز متعددة. لذلك، تُستخدم واجهة [`IEncodingParameters`](../iencodingparameters/) لإنشاء معلمات ترميز الخط المخصصة. |
| [Encode](../../aspose.font/ifontencoding/encode/)(uint, uint) | يقوم بترميز الحرف. بالنسبة لخطوط TTF يكون charCode هو Unicode. |
| [GidToUnicode](../../aspose.font/ifontencoding/gidtounicode/)(GlyphId) | يفك تشفير Gid إلى Unicode. معرف الرمز (Glyph id) هو رقم فريد للرمز، ويعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم رمز، وهو مثال على فئة ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). ومعرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font/ifontencoding/unicodetogid/)(uint) | يفك ترميز Unicode ويعيد معرف الحرف. معرف الحرف هو رقم فريد للحرف، يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم الحرف، وهو مثال على فئة ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |

### انظر أيضًا

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


