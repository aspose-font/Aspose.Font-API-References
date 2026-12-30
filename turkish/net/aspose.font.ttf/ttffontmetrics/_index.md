---
title: "Sınıf TtfFontMetrics"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Ttf.TtfFontMetrics sınıfı. TTF Yazı tipi ölçümlerini temsil eder"
type: docs
weight: 920
url: /tr/net/aspose.font.ttf/ttffontmetrics/
---
## TtfFontMetrics class

TTF Yazı tipi ölçümlerini temsil eder.

```csharp
public class TtfFontMetrics : FontMetrics
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| override [Ascender](../../aspose.font.ttf/ttffontmetrics/ascender/) { get; set; } | Ascender değerini alır. |
| override [Descender](../../aspose.font.ttf/ttffontmetrics/descender/) { get; set; } | Descender değerini alır. |
| override [FontBBox](../../aspose.font.ttf/ttffontmetrics/fontbbox/) { get; } | FontBBox değerini alır. |
| override [FontMatrix](../../aspose.font.ttf/ttffontmetrics/fontmatrix/) { get; } | FontBBox değerini alır. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | IsFixedPitch değerini alır. |
| override [LineGap](../../aspose.font.ttf/ttffontmetrics/linegap/) { get; } | LineGap değerini alır. |
| override [TypoAscender](../../aspose.font.ttf/ttffontmetrics/typoascender/) { get; set; } | TypoAscender değerini alır. |
| override [TypoDescender](../../aspose.font.ttf/ttffontmetrics/typodescender/) { get; set; } | TypoDescender değerini alır. |
| override [TypoLineGap](../../aspose.font.ttf/ttffontmetrics/typolinegap/) { get; } | TypoLineGap değerini alır. |
| override [UnitsPerEM](../../aspose.font.ttf/ttffontmetrics/unitsperem/) { get; set; } | UnitsPerEM değerini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Belirli bir Yazı tipi boyutu için ascender'ı döndürür. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Glif BBox'ını döndürür. Glif için BBox tanımlı değilse FontBBox'ı döndürür. Belirli yazı tipi kodlaması miras alanlar tarafından geçersiz kılınabilir. |
| override [GetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/getglyphwidth/)(GlyphId) | Glif kimliğine göre glif genişliğini döndürür. |
| override [GetKerningValue](../../aspose.font.ttf/ttffontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Glif çifti için kerning değerini döndürür. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Belirli bir Yazı tipi boyutu için satır boşluğunu döndürür. |
| override [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring)(string, double) | Dizeyi ölçer ve dize genişliğini döndürür. |
| [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring_1)(uint[], double) | Metni karakter kodları dizisi olarak ölçer ve dize genişliğini döndürür. |
| override [SetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/setglyphwidth/)(GlyphId, double) | Glif genişliğini ayarlar. |

### Ayrıca Bakınız

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


