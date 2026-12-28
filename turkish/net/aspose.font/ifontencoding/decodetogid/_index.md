---
title: "IFontEncoding.DecodeToGid"
second_title: "Aspose.Font for .NET API Referansı"
description: "IFontEncoding yöntemi. Bir karakter kodunu çözer ve glif kimliğini döndürür. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. Örneğin Type1'lerin kimliği, GlyphStringId sınıfının bir örneği olan bir glif adıdır. TTF'lerin kimliği ise GlyphUInt32Id sınıfının bir örneği olan bir int indeksidir. Not: karakter kodu mutlaka bir unicode olmak zorunda değildir. Karakter kodu, Yazı tipi kodlama tablosundaki bir karakter indeksidir."
type: docs
weight: 10
url: /tr/net/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding.DecodeToGid method

Bir karakter kodunu çözer ve glif kimliğini döndürür. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. Örneğin: Type1'in kimliği, ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği olan bir glif adıdır. TTF'in kimliği ise ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olan bir int indeksidir. Not: karakter kodu mutlaka bir unicode olmak zorunda değildir. Karakter kodu, Yazı tipi kodlaması "tablosu" içinde bir karakter indeksidir.

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| charCode | UInt32 | Glyph tanımlayıcısını elde etmek için karakter kodu. |

### Dönüş Değeri

Geçilen charCode ile ilgili glif tanımlayıcısı.

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


