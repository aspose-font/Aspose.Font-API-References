---
title: "Aspose::Font::Conversion::TtfToCffConversionOptions класс"
linktitle: "TtfToCffConversionOptions"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Conversion::TtfToCffConversionOptions класс. Представляет параметры преобразования шрифта TrueType в формат CFF в C++."
type: docs
weight: 300
url: /ru/cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


Представляет параметры для преобразования шрифта TrueType в формат CFF.

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | Указывает имя шрифта CFF, создаваемого при преобразовании шрифта TrueType в CFF. Если пусто, используется имя оригинального шрифта TrueType. |
| [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | Указывает, следует ли генерировать шрифт CFF с CID‑ключом при преобразовании шрифта TrueType в CFF. Если **true**, генерируется шрифт CFF с CID‑ключом, позволяющий сохранить до 65 535 глифов оригинального шрифта TrueType, но без информации о кодировке. Если **false**, генерируется обычный шрифт CFF, позволяющий сохранить информацию о кодировке, но ограничивая количество закодированных глифов 255. Значение по умолчанию — true. |
| [get_Ordering](./get_ordering/)() const | Указывает компонент Ordering оператора ROS (Registry, Ordering, Supplement) для генерируемого шрифта CFF с CID‑ключом. Это значение используется только когда [GenerateCIDKeyedFont](../) установлено в **true**. Значение по умолчанию — "Identity". |
| [get_Registry](./get_registry/)() const | Указывает компонент Registry оператора ROS (Registry, Ordering, Supplement) для генерируемого шрифта CFF с CID‑ключом. Это значение используется только когда [GenerateCIDKeyedFont](../) установлено в **true**. Значение по умолчанию — "Adobe". |
| [get_Supplement](./get_supplement/)() const | Указывает компонент Supplement оператора ROS (Registry, Ordering, Supplement) для генерируемого шрифта CFF с CID‑ключом. Это значение используется только когда [GenerateCIDKeyedFont](../) установлено в **true**. Значение по умолчанию — 0. |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | Стратегия, используемая для обновления строк в структуре CFF String INDEX при преобразовании шрифта из TTF в формат CFF. По умолчанию используется параметр [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/). |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | Указывает имя шрифта CFF, создаваемого при преобразовании шрифта TrueType в CFF. Если пусто, используется имя оригинального шрифта TrueType. |
| [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | Указывает, следует ли генерировать шрифт CFF с CID‑ключом при преобразовании шрифта TrueType в CFF. Если **true**, генерируется шрифт CFF с CID‑ключом, позволяющий сохранить до 65 535 глифов оригинального шрифта TrueType, но без информации о кодировке. Если **false**, генерируется обычный шрифт CFF, позволяющий сохранить информацию о кодировке, но ограничивая количество закодированных глифов 255. Значение по умолчанию — true. |
| [set_Ordering](./set_ordering/)(const System::String\&) | Указывает компонент Ordering оператора ROS (Registry, Ordering, Supplement) для генерируемого шрифта CFF с CID‑ключом. Это значение используется только когда [GenerateCIDKeyedFont](../) установлено в **true**. Значение по умолчанию — "Identity". |
| [set_Registry](./set_registry/)(const System::String\&) | Указывает компонент Registry оператора ROS (Registry, Ordering, Supplement) для генерируемого шрифта CFF с CID‑ключом. Это значение используется только когда [GenerateCIDKeyedFont](../) установлено в **true**. Значение по умолчанию — "Adobe". |
| [set_Supplement](./set_supplement/)(int32_t) | Указывает компонент Supplement оператора ROS (Registry, Ordering, Supplement) для генерируемого шрифта CFF с CID‑ключом. Это значение используется только когда [GenerateCIDKeyedFont](../) установлено в **true**. Значение по умолчанию — 0. |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | Стратегия, используемая для обновления строк в структуре CFF String INDEX при преобразовании шрифта из TTF в формат CFF. По умолчанию используется параметр [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/). |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## См. также

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
