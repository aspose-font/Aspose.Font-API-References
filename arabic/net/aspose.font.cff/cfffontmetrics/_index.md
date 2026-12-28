---
title: "فئة CffFontMetrics"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "فئة Aspose.Font.Cff.CffFontMetrics. تمثل مقاييس خط CFF"
type: docs
weight: 40
url: /ar/net/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class

يمثل مقاييس خط CFF.

```csharp
public class CffFontMetrics : FontMetrics
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| override [Ascender](../../aspose.font.cff/cfffontmetrics/ascender/) { get; } | يحصل على قيمة Ascender. |
| override [Descender](../../aspose.font.cff/cfffontmetrics/descender/) { get; } | يحصل على قيمة Descender. |
| override [FontBBox](../../aspose.font.cff/cfffontmetrics/fontbbox/) { get; } | يحصل على قيمة FontBBox. |
| override [FontMatrix](../../aspose.font.cff/cfffontmetrics/fontmatrix/) { get; } | يحصل على قيمة FontMatrix. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | يحصل على قيمة IsFixedPitch. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | يحصل على قيمة LineGap. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | يحصل على قيمة TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | يحصل على قيمة TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | يحصل على قيمة TypoLineGap. |
| override [UnitsPerEM](../../aspose.font.cff/cfffontmetrics/unitsperem/) { get; } | يحصل على قيمة UnitsPerEM. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | يعيد ascender لحجم خط محدد. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | يعيد descender لحجم خط محدد. |
| [GetFontMatrixForGlyph](../../aspose.font.cff/cfffontmetrics/getfontmatrixforglyph/)(GlyphId) | يحسب مصفوفة التحويل للـ glyph المحدد بالمعرف. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | يعيد BBox للglyph. يعيد FontBBox إذا لم يتم تعريف BBox للglyph. قد يتم تجاوزها بواسطة مشتقين من ترميز الخط المحدد. |
| override [GetGlyphWidth](../../aspose.font.cff/cfffontmetrics/getglyphwidth/)(GlyphId) | يرجع عرض glyph. قد يتم تجاوزها من قبل وراثي تشفير الخط المحددين. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | يعيد قيمة kerning للزوج glyph. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | يعيد descender لحجم خط محدد. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | يعيد descender لحجم خط محدد. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | يعيد الفجوة بين السطور لحجم خط محدد. |
| override [MeasureString](../../aspose.font.cff/cfffontmetrics/measurestring/)(string, double) | يقيس السلسلة ويعيد عرض السلسلة. |
| override [SetGlyphWidth](../../aspose.font.cff/cfffontmetrics/setglyphwidth/)(GlyphId, double) | يضبط عرض glyph. |

### انظر أيضًا

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


