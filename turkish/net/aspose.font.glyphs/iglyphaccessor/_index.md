---
title: "IGlyphAccessor arayüzü"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Glyphs.IGlyphAccessor arayüzü. Belirtilen glif tanımlayıcılarını ve glifleri almak için işlevselliği tanımlar"
type: docs
weight: 500
url: /tr/net/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor interface

Belirtilen glif tanımlayıcılarını ve glifleri almak için işlevselliği tanımlar.

```csharp
public interface IGlyphAccessor
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [GlyphIdType](../../aspose.font.glyphs/iglyphaccessor/glyphidtype/) { get; } | Glif kimliği türü belirtimi. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [GetAllGlyphIds](../../aspose.font.glyphs/iglyphaccessor/getallglyphids/)() | Yazı tipinde mevcut olan tüm glif kimliklerini döndürür. Glif kimliği, glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır, ([`GlyphStringId`](../glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir, ([`GlyphUInt32Id`](../glyphuint32id/)) sınıfının bir örneğidir. |
| [GetGlyphById](../../aspose.font.glyphs/iglyphaccessor/getglyphbyid/)(GlyphId) | Glif kimliği ile glifi döndürür. Glif kimliği, glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. GlyphId - türetilmiş nesnedir. Örneğin: Type1'in kimliği bir glif adıdır, ([`GlyphStringId`](../glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir, ([`GlyphUInt32Id`](../glyphuint32id/)) sınıfının bir örneğidir. |
| [GetGlyphsForText](../../aspose.font.glyphs/iglyphaccessor/getglyphsfortext/)(string) | Metin için glif temsili al. |

### Ayrıca Bakınız

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


