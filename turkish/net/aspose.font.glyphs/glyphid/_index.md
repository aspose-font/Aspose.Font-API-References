---
title: "GlyphId sınıfı"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Glyphs.GlyphId sınıfı. Yazı tipinde mevcut glif kimliklerini temsil eder. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. Örneğin Type1'lerin kimliği, GlyphStringId sınıfının bir glif adı örneğidir. TTF'lerin kimliği ise GlyphUInt32Id sınıfının bir int indeks örneğidir."
type: docs
weight: 440
url: /tr/net/aspose.font.glyphs/glyphid/
---
## GlyphId class

Yazı tipinde mevcut glif kimliklerini temsil eder. Glif kimliği, yazı tipi türüne bağlı olarak bir glif için benzersiz bir sayıdır. Örneğin: Type1'in kimliği bir glif adıdır, ([`GlyphStringId`](../glyphstringid/)) sınıfının bir örneği. TTF'nin kimliği bir int indeksdir, ([`GlyphUInt32Id`](../glyphuint32id/)) sınıfının bir örneği.

```csharp
public abstract class GlyphId
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| override [Equals](../../aspose.font.glyphs/glyphid/equals/)(object) | İki glif kimliği eşit değilse true döndürür. |
| abstract [GetHashCode](../../aspose.font.glyphs/glyphid/gethashcode/)() | Nesnenin hashcode'unu döndürür. |
| virtual [ToGlyphStringId](../../aspose.font.glyphs/glyphid/toglyphstringid/)() | GlyphUInt32Id'ye sanal dönüştürme. GlyphUInt32Id, örnek döndürmek için geçersiz kılar. |
| virtual [ToGlyphUInt32Id](../../aspose.font.glyphs/glyphid/toglyphuint32id/)() | GlyphUInt32Id'ye sanal dönüştürme. GlyphUInt32Id, örnek döndürmek için geçersiz kılar. |
| abstract [ToString](../../aspose.font.glyphs/glyphid/tostring/)() | Glif kimliğinin dize temsilini döndürür. |
| [operator ==](../../aspose.font.glyphs/glyphid/op_equality/) | İki glif kimliği eşitse true döndürür. |
| [operator !=](../../aspose.font.glyphs/glyphid/op_inequality/) | İki glif kimliği eşit değilse true döndürür. |

### Ayrıca Bakınız

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


