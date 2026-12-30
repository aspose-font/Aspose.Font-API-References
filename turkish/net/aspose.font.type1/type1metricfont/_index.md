---
title: "Sınıf Type1MetricFont"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Type1.Type1MetricFont sınıfı. Type1 metrik font uygulaması. Bu type1 font yalnızca metrikler kullanılarak oluşturulur. Glif getirme işlevleri ve gerçek font gerektiren bazı diğer işlevler izin verilmez; izin verilmeyen işlevler Type1NotSupportedException istisnasını fırlatır. Diğer özellikler FontName, Weight, Metrics ve Encoding metrik dosyasından kullanılır."
type: docs
weight: 1520
url: /tr/net/aspose.font.type1/type1metricfont/
---
## Type1MetricFont class

Type1 ölçüm yazı tipi uygulaması. Bu type1 yazı tipi yalnızca ölçümler kullanılarak oluşturulur. Glif alma işlevleri ve gerçek yazı tipi gerektiren diğer bazı işlevler izin verilmez, izin verilmeyen işlevler Type1NotSupportedException istisnasını fırlatır. Diğer özellikler (FontName, Weight, Metrics ve Encoding) ölçüm dosyasından kullanılır.

```csharp
public class Type1MetricFont : Type1Font
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1metricfont/encoding/) { get; } | Kodlama metrik dosyasında tanımlanır. StandardAdobeEncoding: kodlama otomatik olarak doldurulur. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Font tanımını alır. |
| override [FontFamily](../../aspose.font.type1/type1metricfont/fontfamily/) { get; } | Font ailesini alır. |
| override [FontName](../../aspose.font.type1/type1metricfont/fontname/) { get; } | Font adını alır. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Font adlarını alır. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Font kaydetme işlevselliğini alır. |
| override [FontStyle](../../aspose.font.type1/type1metricfont/fontstyle/) { get; } | Font stilini alır. Bu, genelleştirilmiş bir türde hesaplanan ve temsil edilen bir değerdir. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Font tipini alır. FontType.Type1 değerini döndürür. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font glif erişicisi. Glifleri ve glif tanımlayıcılarını alır. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Glif kimliği türü belirtimi. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Font metriklerini alır. |
| override [NumGlyphs](../../aspose.font.type1/type1metricfont/numglyphs/) { get; } | Fonttaki glif sayısını alır. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | postscript Yazı tipi adlarını alır. |
| override [Style](../../aspose.font.type1/type1metricfont/style/) { get; } | Font stilini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/)(FontType) | Fontu başka bir formata dönüştürür. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Fontu belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1metricfont/getallglyphids/)() | Fontta mevcut olan tüm glif kimliklerini döndürür. `Type1MetricFont` tipi için desteklenmez. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid)(GlyphId) | Glif kimliğine göre glifi döndürür. `Type1MetricFont` tipi için desteklenmez. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid_1)(string) | Glif kimliğine göre glifi döndürür. `Type1MetricFont` tipi için desteklenmez. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/)(uint) | Glifi glif kimliğiyle döndürür. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Metin için glif temsili alır. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Fontu orijinal formatta kaydeder. |
| virtual [Save](../../aspose.font/font/save/)(string) | Fontu orijinal formatta kaydeder. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Fontu belirtilen formatta kaydeder. |

## Örnekler

Not: Metrik dosyası Kodlamayı "FontSpecific" olarak tanımlıyorsa, kullanıcı aşağıdaki şekilde belirli kodlamayı sağlamalıdır:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Ayrıca Bakınız

* class [Type1Font](../type1font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


