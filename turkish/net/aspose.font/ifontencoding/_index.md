---
title: "Arayüz IFontEncoding"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.IFontEncoding arabirimi. Font kodlaması için bir arabirim tanımlar"
type: docs
weight: 530
url: /tr/net/aspose.font/ifontencoding/
---
## IFontEncoding interface

Font kodlaması için bir arabirim tanımlar.

```csharp
public interface IFontEncoding
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [DecodeToGid](../../aspose.font/ifontencoding/decodetogid/)(uint) | Bir karakter kodunu çözer ve glif kimliğini döndürür. Glif kimliği, font tipine bağlı olarak benzersiz bir sayıdır. Örneğin: Type1'in kimliği bir glif adıdır ve ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int dizini olup, ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneğidir. Not: karakter kodu mutlaka unicode olmak zorunda değildir. Karakter kodu, Font kodlama "tablosu"ndaki bir karakter indeksidir. |
| [DecodeToGidParameterized](../../aspose.font/ifontencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametreli çözümleme yöntemi. Bazı font tipleri birden fazla kodlama algoritması/haritasına sahip olabilir. Bu nedenle, [`IEncodingParameters`](../iencodingparameters/) arabirimi somut font kodlama parametreleri oluşturmak için kullanılır. |
| [Encode](../../aspose.font/ifontencoding/encode/)(uint, uint) | Glifi kodlar. TTF fontları için charCode unicode'dur. |
| [GidToUnicode](../../aspose.font/ifontencoding/gidtounicode/)(GlyphId) | Gid'yi unicode'a çözer. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır, ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int dizinidir, ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneğidir. |
| [UnicodeToGid](../../aspose.font/ifontencoding/unicodetogid/)(uint) | Bir unicode değeri çözer ve glif kimliğini döndürür. Glif kimliği, font tipine bağlı olarak benzersiz bir sayıdır. Örneğin: Type1'in kimliği bir glif adıdır ve ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int dizini olup, ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneğidir. |

### Ayrıca Bakınız

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


