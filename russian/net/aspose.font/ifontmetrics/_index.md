---
title: "Интерфейс IFontMetrics"
second_title: "Справочник API Aspose.Font для .NET"
description: "Интерфейс Aspose.Font.IFontMetrics. Определяет интерфейс для инструментов метрик шрифтов"
type: docs
weight: 540
url: /ru/net/aspose.font/ifontmetrics/
---
## IFontMetrics interface

Определяет интерфейс для инструментов метрик шрифтов.

```csharp
public interface IFontMetrics
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Ascender](../../aspose.font/ifontmetrics/ascender/) { get; set; } | Получает значение восходящего знака шрифта в единицах шрифта. |
| [Descender](../../aspose.font/ifontmetrics/descender/) { get; set; } | Получает значение нисходящего знака шрифта в единицах шрифта. |
| [FontBBox](../../aspose.font/ifontmetrics/fontbbox/) { get; } | Получает ограничивающий прямоугольник шрифта. |
| [FontMatrix](../../aspose.font/ifontmetrics/fontmatrix/) { get; } | Получает матрицу трансформации шрифта. |
| [IsFixedPitch](../../aspose.font/ifontmetrics/isfixedpitch/) { get; } | True, если шрифт моноширинный. |
| [LineGap](../../aspose.font/ifontmetrics/linegap/) { get; } | Получает значение LineGap шрифта в единицах шрифта. |
| [TypoAscender](../../aspose.font/ifontmetrics/typoascender/) { get; set; } | Получает типографическое значение восходящего знака шрифта в единицах шрифта. |
| [TypoDescender](../../aspose.font/ifontmetrics/typodescender/) { get; set; } | Получает типографическое значение нисходящего знака шрифта в единицах шрифта. |
| [TypoLineGap](../../aspose.font/ifontmetrics/typolinegap/) { get; } | Получает типографическое значение LineGap шрифта в единицах шрифта. |
| [UnitsPerEM](../../aspose.font/ifontmetrics/unitsperem/) { get; set; } | Получает количество единиц на em. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetAscender](../../aspose.font/ifontmetrics/getascender/)(double) | Возвращает ascender для конкретного размера шрифта. |
| [GetDescender](../../aspose.font/ifontmetrics/getdescender/)(double) | Возвращает descender для конкретного размера шрифта. |
| [GetGlyphBBox](../../aspose.font/ifontmetrics/getglyphbbox/)(GlyphId) | Возвращает BBox глифа. |
| [GetGlyphWidth](../../aspose.font/ifontmetrics/getglyphwidth/)(GlyphId) | Возвращает ширину глифа. |
| [GetKerningValue](../../aspose.font/ifontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Возвращает значение кернинга для пары глифов. |
| [GetTypoAscender](../../aspose.font/ifontmetrics/gettypoascender/)(double) | Возвращает типографический восходящий знак для конкретного размера шрифта. |
| [GetTypoDescender](../../aspose.font/ifontmetrics/gettypodescender/)(double) | Возвращает типографический нисходящий знак для конкретного размера шрифта. |
| [GetTypoLineGap](../../aspose.font/ifontmetrics/gettypolinegap/)(double) | Возвращает line gap для конкретного размера шрифта. |
| [MeasureString](../../aspose.font/ifontmetrics/measurestring/)(string, double) | Измеряет строку и возвращает её ширину. |
| [SetGlyphWidth](../../aspose.font/ifontmetrics/setglyphwidth/)(GlyphId, double) | Устанавливает ширину глифа. |

### См. также

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


