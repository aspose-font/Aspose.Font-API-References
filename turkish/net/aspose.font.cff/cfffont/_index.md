---
title: "Sınıf CffFont"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Cff.CffFont sınıfı. Compact Font Format CFF'yi temsil eder"
type: docs
weight: 30
url: /tr/net/aspose.font.cff/cfffont/
---
## CffFont class

Kompakt Yazı Tipi Formatını (CFF) temsil eder.

```csharp
public class CffFont : Font
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CommonFontsSettings](../../aspose.font.cff/cfffont/commonfontssettings/) { get; set; } | CFF yazı tiplerine ortak ayarları alır/ayarlar. Bu ayarlar farklı senaryolarda kullanılır ve her bireysel yazı tipi için değiştirilebilir. |
| override [Encoding](../../aspose.font.cff/cfffont/encoding/) { get; } | Font kodlamasını alır. |
| override [FontDefinition](../../aspose.font.cff/cfffont/fontdefinition/) { get; } | Font tanımını alır. |
| override [FontFamily](../../aspose.font.cff/cfffont/fontfamily/) { get; set; } | Yazı tipi ailesini alır. Yazı tipi ailesi ayarlayıcısı henüz uygulanmadı. |
| override [FontName](../../aspose.font.cff/cfffont/fontname/) { get; set; } | Yazı tipi yüz adını alır veya ayarlar. |
| override [FontNames](../../aspose.font.cff/cfffont/fontnames/) { get; } | Yazı tipi adlarını al. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Font kaydetme işlevselliğini alır. |
| override [FontStyle](../../aspose.font.cff/cfffont/fontstyle/) { get; } | Font stilini alır. Bu, genelleştirilmiş bir türde hesaplanan ve temsil edilen bir değerdir. |
| override [FontType](../../aspose.font.cff/cfffont/fonttype/) { get; } | Yazı tipi türünü alır. FontType.CFF değerini döndürür. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font glif erişicisi. Glifleri ve glif tanımlayıcılarını alır. |
| override [GlyphIdType](../../aspose.font.cff/cfffont/glyphidtype/) { get; } | Glif kimlik türü tanımını alır. |
| [IsCidKeyedFont](../../aspose.font.cff/cfffont/iscidkeyedfont/) { get; } | Yazı tipinin cid-keyed olduğunu gösteren değeri alır. |
| override [Metrics](../../aspose.font.cff/cfffont/metrics/) { get; } | Font metriklerini alır. |
| override [NumGlyphs](../../aspose.font.cff/cfffont/numglyphs/) { get; } | Fonttaki glif sayısını alır. |
| override [PostscriptNames](../../aspose.font.cff/cfffont/postscriptnames/) { get; } | postscript Yazı tipi adlarını alır. |
| override [Style](../../aspose.font.cff/cfffont/style/) { get; set; } | Yazı tipi stilini alır veya ayarlar. Bu, Yazı tipi dosyası tarafından sağlanan ham bir dize değeridir. |
| [TopDictDataProvider](../../aspose.font.cff/cfffont/topdictdataprovider/) { get; } | Top DICT INDEX yapısındaki ilk üst düzey DICT için erişimciyi alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| override [Convert](../../aspose.font.cff/cfffont/convert/#convert_1)(FontType) | Fontu başka bir formata dönüştürür. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Fontu belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür. |
| override [GetAllGlyphIds](../../aspose.font.cff/cfffont/getallglyphids/)() | Yazı tipinde mevcut olan tüm glif kimliklerinin dizisini döndürür. Glif kimliği, glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. CFF Yazı tipi glif kimliği, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği veya ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. |
| override [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid)(GlyphId) | Glif kimliğiyle glifi döndürür. Glif kimliği, glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. CFF Yazı tipi glif kimliği, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği veya ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_1)(string) | Glif adını kullanarak glifi döndürür. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_2)(uint) | Glifi glif kimliğiyle döndürür. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Metin için glif temsili alır. |
| [GetIndexDataProvider](../../aspose.font.cff/cfffont/getindexdataprovider/)(CffIndexProviderType) | Belirtilen CFF INDEX yapı türü için sağlayıcı alır. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Fontu orijinal formatta kaydeder. |
| virtual [Save](../../aspose.font/font/save/)(string) | Fontu orijinal formatta kaydeder. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Fontu belirtilen formatta kaydeder. |

### Ayrıca Bakınız

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


