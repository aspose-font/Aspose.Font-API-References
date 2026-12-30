---
title: "Класс TtfFontMetrics"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Ttf.TtfFontMetrics. Представляет метрики шрифта TTF"
type: docs
weight: 920
url: /ru/net/aspose.font.ttf/ttffontmetrics/
---
## TtfFontMetrics class

Представляет метрики шрифта TTF.

```csharp
public class TtfFontMetrics : FontMetrics
```

## Свойства

| Имя | Описание |
| --- | --- |
| override [Ascender](../../aspose.font.ttf/ttffontmetrics/ascender/) { get; set; } | Получает значение ascender. |
| override [Descender](../../aspose.font.ttf/ttffontmetrics/descender/) { get; set; } | Получает значение descender. |
| override [FontBBox](../../aspose.font.ttf/ttffontmetrics/fontbbox/) { get; } | Получает значение FontBBox. |
| override [FontMatrix](../../aspose.font.ttf/ttffontmetrics/fontmatrix/) { get; } | Получает значение FontBBox. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Получает значение IsFixedPitch. |
| override [LineGap](../../aspose.font.ttf/ttffontmetrics/linegap/) { get; } | Получает значение LineGap. |
| override [TypoAscender](../../aspose.font.ttf/ttffontmetrics/typoascender/) { get; set; } | Получает значение TypoAscender. |
| override [TypoDescender](../../aspose.font.ttf/ttffontmetrics/typodescender/) { get; set; } | Получает значение TypoDescender. |
| override [TypoLineGap](../../aspose.font.ttf/ttffontmetrics/typolinegap/) { get; } | Получает значение TypoLineGap. |
| override [UnitsPerEM](../../aspose.font.ttf/ttffontmetrics/unitsperem/) { get; set; } | Получает значение UnitsPerEM. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Возвращает ascender для конкретного размера шрифта. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Возвращает BBox глифа. Возвращает FontBBox, если BBox не был определён для глифа. Может быть переопределено конкретными наследниками кодировки шрифта. |
| override [GetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/getglyphwidth/)(GlyphId) | Возвращает ширину глифа по его идентификатору. |
| override [GetKerningValue](../../aspose.font.ttf/ttffontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Возвращает значение кернинга для пары глифов. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Возвращает line gap для конкретного размера шрифта. |
| override [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring)(string, double) | Измеряет строку и возвращает её ширину. |
| [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring_1)(uint[], double) | Измеряет текст, представленный массивом кодов символов, и возвращает ширину строки. |
| override [SetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/setglyphwidth/)(GlyphId, double) | Устанавливает ширину глифа. |

### См. также

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


