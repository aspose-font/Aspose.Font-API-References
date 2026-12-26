---
title: "Класс Aspose::Font::IFontMetrics"
linktitle: "IFontMetrics"
second_title: "Aspose.Font для C++"
description: "Класс Aspose::Font::IFontMetrics. Определяет интерфейс для инструментов метрик Font в C++."
type: docs
weight: 1600
url: /ru/cpp/aspose.font/ifontmetrics/
---
## IFontMetrics class


Определяет интерфейс для инструментов метрик [Font](../font/).

```cpp
class IFontMetrics : public virtual System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| virtual [get_Ascender](./get_ascender/)() | Получает значение ascender шрифта [Font](../font/) в единицах шрифта. |
| virtual [get_Descender](./get_descender/)() | Получает значение descender шрифта [Font](../font/) в единицах шрифта. |
| virtual [get_FontBBox](./get_fontbbox/)() | Получает ограничивающий прямоугольник [Font](../font/). |
| virtual [get_FontMatrix](./get_fontmatrix/)() | Получает матрицу преобразования [Font](../font/). |
| virtual [get_IsFixedPitch](./get_isfixedpitch/)() | True, если [Font](../font/) моноширинный. |
| virtual [get_LineGap](./get_linegap/)() | Получает значение LineGap шрифта [Font](../font/) в единицах [Font](../font/). |
| virtual [get_TypoAscender](./get_typoascender/)() | Получает типографическое значение ascender шрифта [Font](../font/) в единицах шрифта. |
| virtual [get_TypoDescender](./get_typodescender/)() | Получает типографическое значение descender шрифта [Font](../font/) в единицах [Font](../font/). |
| virtual [get_TypoLineGap](./get_typolinegap/)() | Получает типографическое значение LineGap шрифта [Font](../font/) в единицах [Font](../font/). |
| virtual [get_UnitsPerEM](./get_unitsperem/)() | Получает количество единиц на один em. |
| virtual [GetAscender](./getascender/)(double) | Возвращает ascender для конкретного размера [Font](../font/). |
| virtual [GetDescender](./getdescender/)(double) | Возвращает descender для конкретного размера [Font](../font/). |
| virtual [GetGlyphBBox](./getglyphbbox/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Возвращает BBox глифа. |
| virtual [GetGlyphWidth](./getglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Возвращает ширину глифа. |
| virtual [GetKerningValue](./getkerningvalue/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphId\>\&) | Возвращает значение кернинга для пары глифов. |
| virtual [GetTypoAscender](./gettypoascender/)(double) | Возвращает типографический ascender для конкретного размера [Font](../font/). |
| virtual [GetTypoDescender](./gettypodescender/)(double) | Возвращает типографический descender для конкретного размера [Font](../font/). |
| virtual [GetTypoLineGap](./gettypolinegap/)(double) | Возвращает line gap для конкретного размера [Font](../font/). |
| virtual [MeasureString](./measurestring/)(const System::String\&, double) | Измеряет строку и возвращает её ширину. |
| virtual [set_Ascender](./set_ascender/)(double) | Получает значение ascender шрифта [Font](../font/) в единицах шрифта. |
| virtual [set_Descender](./set_descender/)(double) | Получает значение descender шрифта [Font](../font/) в единицах шрифта. |
| virtual [set_TypoAscender](./set_typoascender/)(double) | Получает типографическое значение ascender шрифта [Font](../font/) в единицах шрифта. |
| virtual [set_TypoDescender](./set_typodescender/)(double) | Получает типографическое значение descender шрифта [Font](../font/) в единицах [Font](../font/). |
| virtual [set_UnitsPerEM](./set_unitsperem/)(uint32_t) | Получает количество единиц на один em. |
| virtual [SetGlyphWidth](./setglyphwidth/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, double) | Устанавливает ширину глифа. |
## См. также

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
