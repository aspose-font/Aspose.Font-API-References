---
title: "Класс TtfHmtxTable"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.TtfTables.TtfHmtxTable. Представляет таблицу hmtx файла шрифта TTF"
type: docs
weight: 1150
url: /ru/net/aspose.font.ttftables/ttfhmtxtable/
---
## TtfHmtxTable class

Представляет таблицу "hmtx" файла шрифта TTF.

```csharp
public class TtfHmtxTable : TtfTableBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [AdditionalAdvanceWidth](../../aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/) { get; } | В таблице hmtx могут быть случаи, когда общее количество глифов не равно hhea.numberOfHMetrics. Для этих случаев таблица hmtx содержит дополнительный массив 'leftSideBearing', соответствующий свойству [`LeftSidebearings`](./leftsidebearings/). Однако глифы с индексами от hhea.numOfLongHorMetrics до maxp.numGlyphs также имеют ширины. И эти ширины в соответствии со спецификацией для таблицы hmtx имеют такие значения: "Здесь advanceWidth считается равным advanceWidth последней записи выше". |
| [HMetrics](../../aspose.font.ttftables/ttfhmtxtable/hmetrics/) { get; } | Получает горизонтальные метрики. |
| [LeftSidebearings](../../aspose.font.ttftables/ttfhmtxtable/leftsidebearings/) { get; } | Получает левосторонние отступы. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Получает смещение от начала sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Ссылка на репозиторий таблиц TTF. |
| static [Tag](../../aspose.font.ttftables/ttfhmtxtable/tag/) { get; } | Получает тег таблицы. |

### См. также

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


