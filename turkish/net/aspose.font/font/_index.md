---
title: "Sınıf Font"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Font sınıfı. Temel Font sınıfını temsil eder"
type: docs
weight: 310
url: /tr/net/aspose.font/font/
---
## Font class

Temel Font sınıfını temsil eder.

```csharp
public abstract class Font : IFont, IFontSaver, IGlyphAccessor
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| abstract [Encoding](../../aspose.font/font/encoding/) { get; } | Font kodlamasını alır. |
| abstract [FontDefinition](../../aspose.font/font/fontdefinition/) { get; } | Font tanımını alır. |
| abstract [FontFamily](../../aspose.font/font/fontfamily/) { get; set; } | Font ailesini alır veya ayarlar. |
| abstract [FontName](../../aspose.font/font/fontname/) { get; set; } | Font yüz adı alır veya ayarlar. |
| abstract [FontNames](../../aspose.font/font/fontnames/) { get; } | Font adlarını alır. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Font kaydetme işlevselliğini alır. |
| abstract [FontStyle](../../aspose.font/font/fontstyle/) { get; } | Font stilini alır. Bu, genelleştirilmiş bir türde hesaplanan ve temsil edilen bir değerdir. |
| abstract [FontType](../../aspose.font/font/fonttype/) { get; } | Font tipini alır. Type1, TrueType vb. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font glif erişicisi. Glifleri ve glif tanımlayıcılarını alır. |
| abstract [GlyphIdType](../../aspose.font/font/glyphidtype/) { get; } | Glyph kimliği türü belirtimi. 'bytes[]' gerçek tipini bilmesi gereken tüketiciler için. |
| abstract [Metrics](../../aspose.font/font/metrics/) { get; } | Font metriklerini alır. |
| abstract [NumGlyphs](../../aspose.font/font/numglyphs/) { get; } | Fonttaki glif sayısını alır. |
| abstract [PostscriptNames](../../aspose.font/font/postscriptnames/) { get; } | postscript Yazı tipi adlarını alır. |
| abstract [Style](../../aspose.font/font/style/) { get; set; } | Font stilini alır veya ayarlar. Bu, Font dosyası tarafından sağlanan ham bir dize değeridir. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [Open](../../aspose.font/font/open/#open_3)(FontDefinition) | FontDefinition nesnesi kullanılarak bir font açar. |
| static [Open](../../aspose.font/font/open/#open_1)(FontType, byte[]) | Font tipi ve font veri bayt dizisi kullanılarak bir font açar. |
| static [Open](../../aspose.font/font/open/#open)(FontType, StreamSource) | Font tipi ve akış kaynağı kullanılarak bir font açar. |
| static [Open](../../aspose.font/font/open/#open_2)(FontType, string) | Font tipi ve font dosya adı kullanılarak bir font açar. |
| abstract [Convert](../../aspose.font/font/convert/#convert_1)(FontType) | Fontu başka bir formata dönüştürür. |
| virtual [Convert](../../aspose.font/font/convert/#convert)(FontType, ConversionOptions) | Fontu belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür. |
| abstract [GetAllGlyphIds](../../aspose.font/font/getallglyphids/)() | Font içinde mevcut olan tüm glyph kimliklerini döndürür. Glyph kimliği, font tipine bağlı olarak bir glyph için benzersiz bir sayıdır. Örneğin: Type1'in kimliği bir glyph adı, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int dizini, ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneğidir. |
| abstract [GetGlyphById](../../aspose.font/font/getglyphbyid/)(GlyphId) | Glyph kimliğine göre glyph döndürür. Glyph kimliği, font tipine bağlı olarak bir glyph için benzersiz bir sayıdır. GlyphId - türetilmiş nesne. Örneğin: Type1'in kimliği bir glyph adı, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int dizini, ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneğidir. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Metin için glif temsili alır. |
| virtual [Save](../../aspose.font/font/save/#save)(Stream) | Fontu orijinal formatta kaydeder. |
| virtual [Save](../../aspose.font/font/save/#save_1)(string) | Fontu orijinal formatta kaydeder. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Fontu belirtilen formatta kaydeder. |

### Ayrıca Bakınız

* interface [IFont](../ifont/)
* interface [IFontSaver](../ifontsaver/)
* interface [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


