---
title: "CffEncoding.DecodeToGid"
second_title: "Aspose.Font for .NET API Referansı"
description: "CffEncoding yöntemi. Geçilen charCode için Gid'yi alır. Bu yöntem, charCode'un geçerli bir CID değeri olması gereken CFF CIDFonts için tasarlanmıştır. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. CFF Yazı tipi glif kimliği, GlyphStringId sınıfının ya da GlyphUInt32Id sınıfının bir örneği olabilir."
type: docs
weight: 10
url: /tr/net/aspose.font.cff/cffencoding/decodetogid/
---
## CffEncoding.DecodeToGid method

Geçilen charCode için Gid'yi alır. Bu yöntem, charCode'un geçerli bir CID değeri olması gereken CFF CIDFonts için tasarlanmıştır. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. CFF Yazı tipi glif kimliği, ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) sınıfının ya da ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneği olabilir.

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| charCode | UInt32 | Glif tanımlayıcısını almak için karakter kodu (CID). |

### Dönüş Değeri

CID ile ilgili glif tanımlayıcısı geçirildi.

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [CffEncoding](../)
* namespace [Aspose.Font.Cff](../../../aspose.font.cff/)
* assembly [Aspose.Font](../../../)


