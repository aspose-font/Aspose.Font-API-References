---
title: "Sınıf CffFontMetrics"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Cff.CffFontMetrics sınıfı. CFF Yazı Tipi ölçümlerini temsil eder."
type: docs
weight: 40
url: /tr/net/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class

CFF Yazı Tipi ölçümlerini temsil eder.

```csharp
public class CffFontMetrics : FontMetrics
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| override [Ascender](../../aspose.font.cff/cfffontmetrics/ascender/) { get; } | Ascender değerini alır. |
| override [Descender](../../aspose.font.cff/cfffontmetrics/descender/) { get; } | Descender değerini alır. |
| override [FontBBox](../../aspose.font.cff/cfffontmetrics/fontbbox/) { get; } | FontBBox değerini alır. |
| override [FontMatrix](../../aspose.font.cff/cfffontmetrics/fontmatrix/) { get; } | FontMatrix değerini alır. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | IsFixedPitch değerini alır. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | LineGap değerini alır. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | TypoAscender değerini alır. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | TypoDescender değerini alır. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | TypoLineGap değerini alır. |
| override [UnitsPerEM](../../aspose.font.cff/cfffontmetrics/unitsperem/) { get; } | UnitsPerEM değerini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Belirli bir Yazı tipi boyutu için ascender'ı döndürür. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| [GetFontMatrixForGlyph](../../aspose.font.cff/cfffontmetrics/getfontmatrixforglyph/)(GlyphId) | Kimliği verilen glif için dönüşüm matrisini hesaplar. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Glif BBox'ını döndürür. Glif için BBox tanımlı değilse FontBBox'ı döndürür. Belirli yazı tipi kodlaması miras alanlar tarafından geçersiz kılınabilir. |
| override [GetGlyphWidth](../../aspose.font.cff/cfffontmetrics/getglyphwidth/)(GlyphId) | Glif genişliğini döndürür. Belirli Yazı Tipi kodlaması miras alanları tarafından geçersiz kılınabilir. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Glif çifti için kerning değerini döndürür. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Belirli bir Yazı tipi boyutu için satır boşluğunu döndürür. |
| override [MeasureString](../../aspose.font.cff/cfffontmetrics/measurestring/)(string, double) | Dizeyi ölçer ve dize genişliğini döndürür. |
| override [SetGlyphWidth](../../aspose.font.cff/cfffontmetrics/setglyphwidth/)(GlyphId, double) | Glif genişliğini ayarlar. |

### Ayrıca Bakınız

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


