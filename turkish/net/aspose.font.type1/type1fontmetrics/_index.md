---
title: "Sınıf Type1FontMetrics"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Type1.Type1FontMetrics sınıfı. Type1 Font ölçümlerini temsil eder."
type: docs
weight: 1510
url: /tr/net/aspose.font.type1/type1fontmetrics/
---
## Type1FontMetrics class

Type1 Yazı tipi ölçümlerini temsil eder.

```csharp
public class Type1FontMetrics : FontMetrics
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| override [Ascender](../../aspose.font.type1/type1fontmetrics/ascender/) { get; } | Ascender değerini alır. |
| [CapHeight](../../aspose.font.type1/type1fontmetrics/capheight/) { get; } | Cap yüksekliği değerini alır. |
| override [Descender](../../aspose.font.type1/type1fontmetrics/descender/) { get; } | Descender değerini alır. |
| override [FontBBox](../../aspose.font.type1/type1fontmetrics/fontbbox/) { get; } | FontBBox değerini alır. |
| override [FontMatrix](../../aspose.font.type1/type1fontmetrics/fontmatrix/) { get; } | Font dönüşüm matrisini alır. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | IsFixedPitch değerini alır. |
| [ItalicAngle](../../aspose.font.type1/type1fontmetrics/italicangle/) { get; } | İtalik açı değerini alır. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | LineGap değerini alır. |
| [StdHW](../../aspose.font.type1/type1fontmetrics/stdhw/) { get; } | StdHW değerini alır. |
| [StdVW](../../aspose.font.type1/type1fontmetrics/stdvw/) { get; } | StdVW değerini alır. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | TypoAscender değerini alır. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | TypoDescender değerini alır. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | TypoLineGap değerini alır. |
| [UnderlinePosition](../../aspose.font.type1/type1fontmetrics/underlineposition/) { get; } | Alt çizgi konum değerini alır. |
| [UnderlineThickness](../../aspose.font.type1/type1fontmetrics/underlinethickness/) { get; } | Alt çizgi kalınlık değerini alır. |
| override [UnitsPerEM](../../aspose.font.type1/type1fontmetrics/unitsperem/) { get; set; } | Alt çizgi UnitsPerEM değerini alır. |
| [Weight](../../aspose.font.type1/type1fontmetrics/weight/) { get; } | Ağırlığı alır. |
| [XHeight](../../aspose.font.type1/type1fontmetrics/xheight/) { get; } | XHeight değerini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Belirli bir Yazı tipi boyutu için ascender'ı döndürür. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Glif BBox'ını döndürür. Glif için BBox tanımlı değilse FontBBox'ı döndürür. Belirli yazı tipi kodlaması miras alanlar tarafından geçersiz kılınabilir. |
| override [GetGlyphWidth](../../aspose.font.type1/type1fontmetrics/getglyphwidth/)(GlyphId) | Glif genişliğini döndürür. Belirli font kodlaması miras alanları tarafından geçersiz kılınabilir. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Glif çifti için kerning değerini döndürür. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Belirli bir Yazı tipi boyutu için satır boşluğunu döndürür. |
| override [MeasureString](../../aspose.font.type1/type1fontmetrics/measurestring/)(string, double) | Dizeyi ölçer ve dize genişliğini döndürür. |
| override [SetGlyphWidth](../../aspose.font.type1/type1fontmetrics/setglyphwidth/)(GlyphId, double) | Glif genişliğini ayarlar. Şu anda desteklenmiyor. |

### Ayrıca Bakınız

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


