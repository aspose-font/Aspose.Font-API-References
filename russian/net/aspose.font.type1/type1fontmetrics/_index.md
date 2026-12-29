---
title: "Класс Type1FontMetrics"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Type1.Type1FontMetrics. Представляет метрики шрифта Type1."
type: docs
weight: 1510
url: /ru/net/aspose.font.type1/type1fontmetrics/
---
## Type1FontMetrics class

Представляет метрики шрифта Type1.

```csharp
public class Type1FontMetrics : FontMetrics
```

## Свойства

| Имя | Описание |
| --- | --- |
| override [Ascender](../../aspose.font.type1/type1fontmetrics/ascender/) { get; } | Получает значение ascender. |
| [CapHeight](../../aspose.font.type1/type1fontmetrics/capheight/) { get; } | Получает значение высоты заглавных букв. |
| override [Descender](../../aspose.font.type1/type1fontmetrics/descender/) { get; } | Получает значение descender. |
| override [FontBBox](../../aspose.font.type1/type1fontmetrics/fontbbox/) { get; } | Получает значение FontBBox. |
| override [FontMatrix](../../aspose.font.type1/type1fontmetrics/fontmatrix/) { get; } | Получает матрицу трансформации шрифта. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Получает значение IsFixedPitch. |
| [ItalicAngle](../../aspose.font.type1/type1fontmetrics/italicangle/) { get; } | Получает значение угла наклона курсивом. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Получает значение LineGap. |
| [StdHW](../../aspose.font.type1/type1fontmetrics/stdhw/) { get; } | Получает значение StdHW. |
| [StdVW](../../aspose.font.type1/type1fontmetrics/stdvw/) { get; } | Получает значение StdVW. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Получает значение TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Получает значение TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Получает значение TypoLineGap. |
| [UnderlinePosition](../../aspose.font.type1/type1fontmetrics/underlineposition/) { get; } | Получает значение позиции подчеркивания. |
| [UnderlineThickness](../../aspose.font.type1/type1fontmetrics/underlinethickness/) { get; } | Получает значение толщины подчеркивания. |
| override [UnitsPerEM](../../aspose.font.type1/type1fontmetrics/unitsperem/) { get; set; } | Получает значение UnitsPerEM подчеркивания. |
| [Weight](../../aspose.font.type1/type1fontmetrics/weight/) { get; } | Получает вес. |
| [XHeight](../../aspose.font.type1/type1fontmetrics/xheight/) { get; } | Получает значение XHeight. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Возвращает ascender для конкретного размера шрифта. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Возвращает BBox глифа. Возвращает FontBBox, если BBox не был определён для глифа. Может быть переопределено конкретными наследниками кодировки шрифта. |
| override [GetGlyphWidth](../../aspose.font.type1/type1fontmetrics/getglyphwidth/)(GlyphId) | Возвращает ширину глифа. Может быть переопределено наследниками конкретного кодирования шрифта. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Возвращает значение кернинга для пары глифов. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Возвращает descender для конкретного размера шрифта. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Возвращает line gap для конкретного размера шрифта. |
| override [MeasureString](../../aspose.font.type1/type1fontmetrics/measurestring/)(string, double) | Измеряет строку и возвращает её ширину. |
| override [SetGlyphWidth](../../aspose.font.type1/type1fontmetrics/setglyphwidth/)(GlyphId, double) | Устанавливает ширину глифа. В настоящее время не поддерживается. |

### См. также

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


