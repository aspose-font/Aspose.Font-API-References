---
title: "TtfEncoding.DecodeToGid"
second_title: "Aspose.Font for .NET API Referansı"
description: "TtfEncoding yöntemi. TTF Yazı tipleri DecodeToGlyphId uygulaması unicode tablosunu bulur ve unicode karakteri için glyph kimliğini döndürür. Glyph kimliği, font tipine bağlı olarak bir glyph için benzersiz bir sayıdır. Örneğin Type1'in kimliği bir glyph adıdır ve GlyphStringId sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve GlyphUInt32Id sınıfının bir örneğidir."
type: docs
weight: 10
url: /tr/net/aspose.font.ttf/ttfencoding/decodetogid/
---
## TtfEncoding.DecodeToGid method

TTF Font'un DecodeToGlyphId uygulaması unicode tablosunu bulur ve unicode karakteri için glyph kimliğini döndürür. Glyph kimliği, font tipine bağlı olarak bir glyph için benzersiz bir sayıdır. Örneğin: Type1'in kimliği bir glyph adıdır ve ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneğidir.

```csharp
public GlyphId DecodeToGid(uint unicode)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| unicode | UInt32 | Glyph tanımlayıcısını elde etmek için karakter kodu. |

### Dönüş Değeri

Geçilen karakter koduyla ilgili glyph tanımlayıcısı.

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


