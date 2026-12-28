---
title: "Arayüz IFontMetrics"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.IFontMetrics arayüzü. Yazı tipi ölçüm araçları için bir arayüz tanımlar"
type: docs
weight: 540
url: /tr/net/aspose.font/ifontmetrics/
---
## IFontMetrics interface

Font ölçü araçları için bir arabirim tanımlar.

```csharp
public interface IFontMetrics
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Ascender](../../aspose.font/ifontmetrics/ascender/) { get; set; } | Yazı tipinin yükseltici değerini font birimlerinde alır. |
| [Descender](../../aspose.font/ifontmetrics/descender/) { get; set; } | Yazı tipinin alçaltıcı değerini font birimlerinde alır. |
| [FontBBox](../../aspose.font/ifontmetrics/fontbbox/) { get; } | Yazı tipinin sınırlayıcı kutusunu alır. |
| [FontMatrix](../../aspose.font/ifontmetrics/fontmatrix/) { get; } | Font dönüşüm matrisini alır. |
| [IsFixedPitch](../../aspose.font/ifontmetrics/isfixedpitch/) { get; } | Doğru, eğer yazı tipi tek aralıklıysa. |
| [LineGap](../../aspose.font/ifontmetrics/linegap/) { get; } | Yazı tipinin LineGap değerini font birimlerinde alır. |
| [TypoAscender](../../aspose.font/ifontmetrics/typoascender/) { get; set; } | Yazı tipinin tipografik yükseltici değerini font birimlerinde alır. |
| [TypoDescender](../../aspose.font/ifontmetrics/typodescender/) { get; set; } | Yazı tipinin tipografik alçaltıcı değerini font birimlerinde alır. |
| [TypoLineGap](../../aspose.font/ifontmetrics/typolinegap/) { get; } | Yazı tipinin tipografik LineGap değerini font birimlerinde alır. |
| [UnitsPerEM](../../aspose.font/ifontmetrics/unitsperem/) { get; set; } | Em başına birimleri alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [GetAscender](../../aspose.font/ifontmetrics/getascender/)(double) | Belirli bir Yazı tipi boyutu için ascender'ı döndürür. |
| [GetDescender](../../aspose.font/ifontmetrics/getdescender/)(double) | Belirli bir Yazı tipi boyutu için descender'ı döndürür. |
| [GetGlyphBBox](../../aspose.font/ifontmetrics/getglyphbbox/)(GlyphId) | Glif BBox'sini döndürür. |
| [GetGlyphWidth](../../aspose.font/ifontmetrics/getglyphwidth/)(GlyphId) | Glif genişliğini döndürür. |
| [GetKerningValue](../../aspose.font/ifontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Glif çifti için kerning değerini döndürür. |
| [GetTypoAscender](../../aspose.font/ifontmetrics/gettypoascender/)(double) | Belirli bir yazı tipi boyutu için tipografik yükselticiyi döndürür. |
| [GetTypoDescender](../../aspose.font/ifontmetrics/gettypodescender/)(double) | Belirli bir yazı tipi boyutu için tipografik alçaltıcıyı döndürür. |
| [GetTypoLineGap](../../aspose.font/ifontmetrics/gettypolinegap/)(double) | Belirli bir Yazı tipi boyutu için satır boşluğunu döndürür. |
| [MeasureString](../../aspose.font/ifontmetrics/measurestring/)(string, double) | Dizeyi ölçer ve dize genişliğini döndürür. |
| [SetGlyphWidth](../../aspose.font/ifontmetrics/setglyphwidth/)(GlyphId, double) | Glif genişliğini ayarlar. |

### Ayrıca Bakınız

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


