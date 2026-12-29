---
title: "الفئة TtfEncoding"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "الفئة Aspose.Font.Ttf.TtfEncoding. تمثّل ترميز خط TTF."
type: docs
weight: 890
url: /ar/net/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class

يمثل ترميز خط TTF.

```csharp
public class TtfEncoding : IFontEncoding
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| [DecodeToGid](../../aspose.font.ttf/ttfencoding/decodetogid/)(uint) | تنفيذ DecodeToGlyphId لخط TTF يجد جدول Unicode ويعيد معرّف glyph للحرف Unicode. معرّف glyph هو رقم فريد للرمز، يعتمد على نوع الخط. على سبيل المثال: معرّف Type1 هو اسم glyph، مثال على الفئة ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). معرّف TTF هو فهرس عدد صحيح، مثال على الفئة ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.ttf/ttfencoding/decodetogidparameterized/)(IEncodingParameters, uint) | الإصدار المعلم يسمح باستخدام جدول CMap محدد (ليس Unicode). |
| [Encode](../../aspose.font.ttf/ttfencoding/encode/)(uint, uint) | يقوم بترميز glyph. بالنسبة لخطوط TTF يكون رمز الحرف يونيكود. |
| [GidToUnicode](../../aspose.font.ttf/ttfencoding/gidtounicode/)(GlyphId) | يفك ترميز معرف glyph إلى يونيكود. معرف glyph هو رقم فريد لـ glyph، يعتمد على نوع الخط. على سبيل المثال: معرف Type1 هو اسم glyph، وهو مثال على فئة ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). معرف TTF هو فهرس عدد صحيح، وهو مثال على فئة ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.ttf/ttfencoding/unicodetogid/)(uint) | يفك ترميز يونيكود ويعيد معرف glyph. |

### انظر أيضًا

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


