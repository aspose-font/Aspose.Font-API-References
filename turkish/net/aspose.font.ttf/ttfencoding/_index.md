---
title: "Sınıf TtfEncoding"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Ttf.TtfEncoding sınıfı. TTF Yazı tipi kodlamasını temsil eder"
type: docs
weight: 890
url: /tr/net/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class

TTF Yazı tipi kodlamasını temsil eder.

```csharp
public class TtfEncoding : IFontEncoding
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [DecodeToGid](../../aspose.font.ttf/ttfencoding/decodetogid/)(uint) | TTF Yazı tipinin DecodeToGlyphId uygulaması unicode tablosunu bulur ve unicode karakteri için glif kimliğini döndürür. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği. TTF'nin kimliği bir int indeksi, ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği. |
| [DecodeToGidParameterized](../../aspose.font.ttf/ttfencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametreli sürüm, belirli bir CMap tablosu (unicode değil) kullanılmasına izin verir. |
| [Encode](../../aspose.font.ttf/ttfencoding/encode/)(uint, uint) | Glifi kodlar. TTF Yazı tipleri için karakter kodu unicode'dir. |
| [GidToUnicode](../../aspose.font.ttf/ttfencoding/gidtounicode/)(GlyphId) | Glif kimliğini unicode'a çözer. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği. TTF'nin kimliği bir int indeksi, ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği. |
| [UnicodeToGid](../../aspose.font.ttf/ttfencoding/unicodetogid/)(uint) | Bir unicode'u çözer ve glif kimliğini döndürür. |

### Ayrıca Bakınız

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


