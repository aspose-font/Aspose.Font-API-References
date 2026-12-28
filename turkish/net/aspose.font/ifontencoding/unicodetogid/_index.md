---
title: "IFontEncoding.UnicodeToGid"
second_title: "Aspose.Font for .NET API Referansı"
description: "IFontEncoding yöntemi. Bir unicode karakterini çözer ve glif kimliğini döndürür. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. Örneğin Type1'lerin kimliği, GlyphStringId sınıfının bir örneği olan bir glif adıdır. TTF'lerin kimliği ise GlyphUInt32Id sınıfının bir örneği olan bir int indeksidir."
type: docs
weight: 50
url: /tr/net/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding.UnicodeToGid method

Bir unicode karakterini çözer ve glif kimliğini döndürür. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. Örneğin: Type1'in kimliği, ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği olan bir glif adıdır. TTF'in kimliği ise ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olan bir int indeksidir.

```csharp
public GlyphId UnicodeToGid(uint unicode)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| unicode | UInt32 | Glyph tanımlayıcısını elde etmek için Unicode. |

### Dönüş Değeri

Geçilen unicode ile ilgili glyph tanımlayıcısı.

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


