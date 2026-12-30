---
title: "Sınıf TtfFont"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Ttf.TtfFont sınıfı. TrueType Font TTF'yi temsil eder"
type: docs
weight: 910
url: /tr/net/aspose.font.ttf/ttffont/
---
## TtfFont class

TrueType Yazı tipini (TTF) temsil eder.

```csharp
public class TtfFont : Font
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [CffFont](../../aspose.font.ttf/ttffont/cfffont/) { get; } | Mevcutsa CFF Fontu alır. |
| override [Encoding](../../aspose.font.ttf/ttffont/encoding/) { get; } | Font kodlamasını alır. |
| override [FontDefinition](../../aspose.font.ttf/ttffont/fontdefinition/) { get; } | Font tanımını alır. |
| override [FontFamily](../../aspose.font.ttf/ttffont/fontfamily/) { get; set; } | Font ailesini alır veya ayarlar. |
| override [FontName](../../aspose.font.ttf/ttffont/fontname/) { get; set; } | Font yüz adı alır veya ayarlar. |
| override [FontNames](../../aspose.font.ttf/ttffont/fontnames/) { get; } | Font adlarını alır. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Font kaydetme işlevselliğini alır. |
| override [FontStyle](../../aspose.font.ttf/ttffont/fontstyle/) { get; } | Font stilini alır. Bu, genelleştirilmiş bir türde hesaplanan ve temsil edilen bir değerdir. |
| override [FontType](../../aspose.font.ttf/ttffont/fonttype/) { get; } | Font tipini alır. FontType.TTF değerini döndürür. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font glif erişicisi. Glifleri ve glif tanımlayıcılarını alır. |
| override [GlyphIdType](../../aspose.font.ttf/ttffont/glyphidtype/) { get; } | Glif kimlik türü tanımını alır. |
| [IsSymbolic](../../aspose.font.ttf/ttffont/issymbolic/) { get; } | Font sembolik ise true döndürür. |
| override [Metrics](../../aspose.font.ttf/ttffont/metrics/) { get; } | Font metriklerini alır. |
| override [NumGlyphs](../../aspose.font.ttf/ttffont/numglyphs/) { get; } | Fonttaki glif sayısını alır. |
| override [PostscriptNames](../../aspose.font.ttf/ttffont/postscriptnames/) { get; } | Postscript Font adlarını alır. |
| override [Style](../../aspose.font.ttf/ttffont/style/) { get; set; } | Font stilini alır veya ayarlar. Bu, Font dosyası tarafından sağlanan ham bir dize değeridir. |
| virtual [TtfTables](../../aspose.font.ttf/ttffont/ttftables/) { get; } | TTF tablolarını alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert_2)(FontType) | Fontu başka bir formata dönüştürür. |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert)(FontType, ConversionOptions) | Fontu belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür. |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_3)(FontType, ICollection&lt;uint&gt;) | Fontu sınırlı karakter kümesiyle başka bir formata dönüştürür |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_1)(FontType, ICollection&lt;uint&gt;, ConversionOptions) | Fontu sınırlı karakter kümesiyle ve belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür. |
| override [GetAllGlyphIds](../../aspose.font.ttf/ttffont/getallglyphids/)() | Fontta mevcut olan tüm glif kimliklerinin dizisini döndürür. Glif kimliği, bir glif için benzersiz bir sayıdır ve font tipine bağlıdır. TTF Font glif kimliği, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği veya ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. İsim (string) glif adreslemesi, TTF Fontlar için Post tablosu eşlemesi aracılığıyla desteklenir. CFF Font içinde ise, CFF yapıları glifleri isimle adreslemek için kullanılır. |
| override [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid)(GlyphId) | Glifi glif kimliğiyle döndürür. Glif kimliği, bir glif için benzersiz bir sayıdır ve font tipine bağlıdır. TTF Font glif kimliği, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği veya ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. İsim (string) glif adreslemesi, TTF Fontlar için Post tablosu eşlemesi aracılığıyla desteklenir. CFF Font içinde ise, CFF yapıları glifleri isimle adreslemek için kullanılır. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_1)(string) | Glifi glif adıyla döndürür. İsim (string) glif adreslemesi, TTF fontlar için Post tablosu eşlemesi aracılığıyla desteklenir. CFF Font içinde ise, CFF yapıları glifleri isimle adreslemek için kullanılır. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_2)(uint) | Glifi glif kimliğiyle döndürür. |
| virtual [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid)(GlyphId, GlyphIdList) | Verilen glif tanımlayıcısı ile bir glif alır ve bu glifin bileşenleriyle glif tanımlayıcıları listesini doldurur. Glif kimliği, bir glif için benzersiz bir sayıdır ve font tipine bağlıdır. TTF Font glif kimliği, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği veya ([`GlyphUInt32Id`](../../aspose.font/glyphuint32id/)) sınıfının bir örneği olabilir. İsim (string) glif adreslemesi, TTF Fontlar için Post tablosu eşlemesi aracılığıyla desteklenir. CFF Font içinde ise, CFF yapıları glifleri isimle adreslemek için kullanılır. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_1)(string, GlyphIdList) | Verilen glif adıyla bir glif alır ve bu glifin bileşenleriyle glif tanımlayıcıları listesini doldurur. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_2)(uint, GlyphIdList) | Verilen glif indeksiyle bir glif alır ve bu glifin bileşenleriyle glif tanımlayıcıları listesini doldurur. |
| override [GetGlyphsForText](../../aspose.font.ttf/ttffont/getglyphsfortext/)(string) | Metin için glif temsili al. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Fontu orijinal formatta kaydeder. |
| virtual [Save](../../aspose.font/font/save/)(string) | Fontu orijinal formatta kaydeder. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Fontu belirtilen formatta kaydeder. |

### Ayrıca Bakınız

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


