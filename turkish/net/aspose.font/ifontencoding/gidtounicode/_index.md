---
title: "IFontEncoding.GidToUnicode"
second_title: "Aspose.Font for .NET API Referansı"
description: "IFontEncoding yöntemi. Gid'yi unicode'a çözer. Glif kimliği, yazı tipi tipine bağlı olarak bir glif için benzersiz bir sayıdır. Örneğin Type1'lerin kimliği, GlyphStringId sınıfının bir glif adı örneğidir. TTF'lerin kimliği, GlyphUInt32Id sınıfının bir int indeks örneğidir."
type: docs
weight: 40
url: /tr/net/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding.GidToUnicode method

Gid'yi unicode'a çözer. Glyph id, font türüne bağlı olarak bir glif için benzersiz bir sayıdır. Örneğin: Type1'in id'si bir glif adıdır, ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği. TTF'in id'si bir int indeksidir, ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneği.

```csharp
public uint GidToUnicode(GlyphId gid)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| gid | GlyphId | Çözülecek sembolün glyph tanımlayıcısı. |

### Dönüş Değeri

Geçilen glyph kimliğiyle ilgili Unicode değeri.

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


