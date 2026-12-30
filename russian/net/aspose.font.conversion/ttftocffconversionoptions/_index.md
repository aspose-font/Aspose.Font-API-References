---
title: "Класс TtfToCffConversionOptions"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Conversion.TtfToCffConversionOptions. Представляет параметры для преобразования шрифта TrueType в формат CFF."
type: docs
weight: 180
url: /ru/net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

Представляет параметры для конвертации шрифта TrueType в формат CFF.

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | По умолчанию конструктор. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | Указывает имя шрифта CFF, создаваемого при преобразовании шрифта TrueType в CFF. Если пусто, используется имя оригинального шрифта TrueType. |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | Указывает, следует ли генерировать шрифт CFF с CID‑ключом при преобразовании шрифта TrueType в CFF. Если `true`, генерируется шрифт CFF с CID‑ключом, позволяющий сохранить до 65 535 глифов из оригинального шрифта TrueType, но без информации о кодировке. Если `false`, генерируется обычный шрифт CFF, позволяющий сохранить информацию о кодировке, но ограничивая количество закодированных глифов до 255. Значение по умолчанию — true. |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | Указывает компонент Ordering оператора ROS (Registry, Ordering, Supplement) для генерируемого шрифта CFF с CID‑ключом. Это значение используется только когда [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) установлено в `true`. Значение по умолчанию — "Identity". |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | Указывает компонент Registry оператора ROS (Registry, Ordering, Supplement) для генерируемого шрифта CFF с CID‑ключом. Это значение используется только когда [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) установлено в `true`. Значение по умолчанию — "Adobe". |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | Указывает компонент Supplement оператора ROS (Registry, Ordering, Supplement) для генерируемого шрифта CFF с CID‑ключом. Это значение используется только когда [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) установлено в `true`. Значение по умолчанию — 0. |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | Стратегия, используемая для обновления строк в структуре CFF String INDEX при преобразовании шрифта из TTF в формат CFF. По умолчанию используется параметр SearchForDuplicates. |

### См. также

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


