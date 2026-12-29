---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData класс"
linktitle: "OtlGlyphGeometryData"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData класс. Представляет геометрические данные глифа в C++."
type: docs
weight: 900
url: /ru/cpp/aspose.font.otl.advancedtypographictables/otlglyphgeometrydata/
---
## OtlGlyphGeometryData class


Представляет геометрические данные глифа.

```cpp
class OtlGlyphGeometryData : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_Width](./get_width/)() const | ширина геометрии глифа |
| [get_XAdvance](./get_xadvance/)() const | передвижение глифа по x |
| [get_XOffset](./get_xoffset/)() const | смещение глифа по x |
| [get_XPlacement](./get_xplacement/)() const | позиция глифа по x |
| [get_YAdvance](./get_yadvance/)() const | передвижение глифа по y |
| [get_YOffset](./get_yoffset/)() const | смещение глифа по y |
| [get_YPlacement](./get_yplacement/)() const | позиция глифа по y |
| [OtlGlyphGeometryData](./otlglyphgeometrydata/)() |  |
| [set_Width](./set_width/)(int32_t) | ширина геометрии глифа |
| [set_XAdvance](./set_xadvance/)(int32_t) | передвижение глифа по x |
| [set_XOffset](./set_xoffset/)(int32_t) | смещение глифа по x |
| [set_XPlacement](./set_xplacement/)(int32_t) | позиция глифа по x |
| [set_YAdvance](./set_yadvance/)(int32_t) | передвижение глифа по y |
| [set_YOffset](./set_yoffset/)(int32_t) | смещение глифа по y |
| [set_YPlacement](./set_yplacement/)(int32_t) | позиция глифа по y |
## Поля

| Поле | Описание |
| --- | --- |
| [OffsetsResolved](./offsetsresolved/) | Сервисный флаг. Необходим для исключения многократных вычислений полей XOffset/YXOffset при выполнении специальной логики расчёта этих смещений. |
| [OriginX](./originx/) | Сервисное поле. Оно отсутствует в данных шрифта OTL, но это значение (позиция по x) используется для вычисления XOffset специальной логикой после применения всех lookup‑ов позиционирования. Необходимо для расчёта координаты связанного маркирующего глифа. |
| [OriginY](./originy/) | Сервисное поле. Оно отсутствует в данных шрифта OTL, но это значение (позиция по y) используется для вычисления YOffset специальной логикой после применения всех lookup‑ов позиционирования. Необходимо для расчёта координаты связанного маркирующего глифа. |
## См. также

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
