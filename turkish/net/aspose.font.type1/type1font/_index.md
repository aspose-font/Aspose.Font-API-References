---
title: "Sınıf Type1Font"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Type1.Type1Font sınıfı. Type1 Fontu temsil eder."
type: docs
weight: 1500
url: /tr/net/aspose.font.type1/type1font/
---
## Type1Font class

Type1 Yazı tipini temsil eder.

```csharp
public class Type1Font : Font
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1font/encoding/) { get; } | Font kodlamasını alır. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Font tanımını alır. |
| override [FontFamily](../../aspose.font.type1/type1font/fontfamily/) { get; set; } | Yazı tipi ailesini alır. Yazı tipi ailesi ayarlayıcısı henüz uygulanmadı. |
| override [FontName](../../aspose.font.type1/type1font/fontname/) { get; set; } | Font yüz adını alır. Font yüz adı ayarlayıcısı henüz uygulanmadı. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Font adlarını alır. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Font kaydetme işlevselliğini alır. |
| override [FontStyle](../../aspose.font.type1/type1font/fontstyle/) { get; } | Font stilini alır. Bu, genelleştirilmiş bir türde hesaplanan ve temsil edilen bir değerdir. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Font tipini alır. FontType.Type1 değerini döndürür. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font glif erişicisi. Glifleri ve glif tanımlayıcılarını alır. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Glif kimliği türü belirtimi. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Font metriklerini alır. |
| override [NumGlyphs](../../aspose.font.type1/type1font/numglyphs/) { get; } | Fonttaki glif sayısını alır. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | postscript Yazı tipi adlarını alır. |
| override [Style](../../aspose.font.type1/type1font/style/) { get; set; } | Font stilini alır. Bu, Font dosyası tarafından sağlanan ham bir dizedir. Stil ayarlayıcısı henüz uygulanmadı. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/#convert_1)(FontType) | Fontu başka bir formata dönüştürür. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Fontu belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1font/getallglyphids/)() | Fontta mevcut olan tüm glif kimliklerinin dizisini döndürür. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Type1 Font glif kimliği, ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) sınıfının bir örneği ya da ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. |
| override [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid)(GlyphId) | Glif kimliğine göre glifi döndürür. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Type1 Font glif kimliği, ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) sınıfının bir örneği ya da ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. |
| virtual [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_1)(string) | Glifi glif kimliğiyle döndürür. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_2)(uint) | Glifi glif kimliğiyle döndürür. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Metin için glif temsili alır. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Fontu orijinal formatta kaydeder. |
| virtual [Save](../../aspose.font/font/save/)(string) | Fontu orijinal formatta kaydeder. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Fontu belirtilen formatta kaydeder. |

### Ayrıca Bakınız

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


