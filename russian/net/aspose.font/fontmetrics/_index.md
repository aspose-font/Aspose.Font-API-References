---
title: "Класс FontMetrics"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.FontMetrics. Представляет метрики шрифта"
type: docs
weight: 360
url: /ru/net/aspose.font/fontmetrics/
---
## FontMetrics class

Представляет метрики шрифта.

```csharp
public abstract class FontMetrics : IFontMetrics
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [Ascender](../../aspose.font/fontmetrics/ascender/) { get; set; } | Получает значение Ascender. |
| virtual [Descender](../../aspose.font/fontmetrics/descender/) { get; set; } | Получает значение Descender. |
| virtual [FontBBox](../../aspose.font/fontmetrics/fontbbox/) { get; } | Получает значение FontBBox. |
| virtual [FontMatrix](../../aspose.font/fontmetrics/fontmatrix/) { get; } | Получает значение FontMatrix. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Получает значение IsFixedPitch. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Получает значение LineGap. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Получает значение TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Получает значение TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Получает значение TypoLineGap. |
| virtual [UnitsPerEM](../../aspose.font/fontmetrics/unitsperem/) { get; set; } | Получает значение UnitsPerEM. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Возвращает ascender для конкретного размера шрифта. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Возвращает BBox глифа. Возвращает FontBBox, если BBox не был определён для глифа. Может быть переопределено конкретными наследниками кодировки шрифта. |
| virtual [GetGlyphWidth](../../aspose.font/fontmetrics/getglyphwidth/)(GlyphId) | Возвращает ширину глифа. Может быть переопределено конкретными наследниками кодировки шрифта. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Возвращает значение кернинга для пары глифов. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Возвращает line gap для конкретного размера шрифта. |
| abstract [MeasureString](../../aspose.font/fontmetrics/measurestring/)(string, double) | Измеряет строку и возвращает её ширину. |
| abstract [SetGlyphWidth](../../aspose.font/fontmetrics/setglyphwidth/)(GlyphId, double) | Устанавливает ширину глифа. |

### См. также

* interface [IFontMetrics](../ifontmetrics/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


