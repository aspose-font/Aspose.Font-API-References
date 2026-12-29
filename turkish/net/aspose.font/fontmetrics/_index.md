---
title: "Sınıf FontMetrics"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.FontMetrics sınıfı. Yazı tipi ölçümlerini temsil eder"
type: docs
weight: 360
url: /tr/net/aspose.font/fontmetrics/
---
## FontMetrics class

Font ölçümlerini temsil eder.

```csharp
public abstract class FontMetrics : IFontMetrics
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [Ascender](../../aspose.font/fontmetrics/ascender/) { get; set; } | Ascender değerini alır. |
| virtual [Descender](../../aspose.font/fontmetrics/descender/) { get; set; } | Descender değerini alır. |
| virtual [FontBBox](../../aspose.font/fontmetrics/fontbbox/) { get; } | FontBBox değerini alır. |
| virtual [FontMatrix](../../aspose.font/fontmetrics/fontmatrix/) { get; } | FontMatrix değerini alır. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | IsFixedPitch değerini alır. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | LineGap değerini alır. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | TypoAscender değerini alır. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | TypoDescender değerini alır. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | TypoLineGap değerini alır. |
| virtual [UnitsPerEM](../../aspose.font/fontmetrics/unitsperem/) { get; set; } | UnitsPerEM değerini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Belirli bir Yazı tipi boyutu için ascender'ı döndürür. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Glif BBox'ını döndürür. Glif için BBox tanımlı değilse FontBBox'ı döndürür. Belirli yazı tipi kodlaması miras alanlar tarafından geçersiz kılınabilir. |
| virtual [GetGlyphWidth](../../aspose.font/fontmetrics/getglyphwidth/)(GlyphId) | Glif genişliğini döndürür. Belirli yazı tipi kodlaması miras alanları tarafından geçersiz kılınabilir. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Glif çifti için kerning değerini döndürür. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Belirli bir Yazı tipi boyutu için satır boşluğunu döndürür. |
| abstract [MeasureString](../../aspose.font/fontmetrics/measurestring/)(string, double) | Dizeyi ölçer ve dize genişliğini döndürür. |
| abstract [SetGlyphWidth](../../aspose.font/fontmetrics/setglyphwidth/)(GlyphId, double) | Glif genişliğini ayarlar. |

### Ayrıca Bakınız

* interface [IFontMetrics](../ifontmetrics/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


