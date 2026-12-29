---
title: "Класс CffFontMetrics"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Cff.CffFontMetrics. Представляет метрики шрифта CFF"
type: docs
weight: 40
url: /ru/net/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class

Представляет метрики шрифта CFF.

```csharp
public class CffFontMetrics : FontMetrics
```

## Свойства

| Имя | Описание |
| --- | --- |
| override [Ascender](../../aspose.font.cff/cfffontmetrics/ascender/) { get; } | Получает значение Ascender. |
| override [Descender](../../aspose.font.cff/cfffontmetrics/descender/) { get; } | Получает значение Descender. |
| override [FontBBox](../../aspose.font.cff/cfffontmetrics/fontbbox/) { get; } | Получает значение FontBBox. |
| override [FontMatrix](../../aspose.font.cff/cfffontmetrics/fontmatrix/) { get; } | Получает значение FontMatrix. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Получает значение IsFixedPitch. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Получает значение LineGap. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Получает значение TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Получает значение TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Получает значение TypoLineGap. |
| override [UnitsPerEM](../../aspose.font.cff/cfffontmetrics/unitsperem/) { get; } | Получает значение UnitsPerEM. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Возвращает ascender для конкретного размера шрифта. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Возвращает descender для конкретного размера шрифта. |
| [GetFontMatrixForGlyph](../../aspose.font.cff/cfffontmetrics/getfontmatrixforglyph/)(GlyphId) | Вычисляет матрицу преобразования для глифа, указанного по идентификатору. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Возвращает BBox глифа. Возвращает FontBBox, если BBox не был определён для глифа. Может быть переопределено конкретными наследниками кодировки шрифта. |
| override [GetGlyphWidth](../../aspose.font.cff/cfffontmetrics/getglyphwidth/)(GlyphId) | Возвращает ширину глифа. Может быть переопределено наследниками конкретного кодирования шрифта. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Возвращает значение кернинга для пары глифов. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Возвращает line gap для конкретного размера шрифта. |
| override [MeasureString](../../aspose.font.cff/cfffontmetrics/measurestring/)(string, double) | Измеряет строку и возвращает её ширину. |
| override [SetGlyphWidth](../../aspose.font.cff/cfffontmetrics/setglyphwidth/)(GlyphId, double) | Устанавливает ширину глифа. |

### См. также

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


