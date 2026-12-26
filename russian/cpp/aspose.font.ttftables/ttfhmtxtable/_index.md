---
title: "Aspose::Font::TtfTables::TtfHmtxTable класс"
linktitle: "TtfHmtxTable"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::TtfTables::TtfHmtxTable класс. Представляет таблицу \\\"hmtx\\\" файла TTF Font в C++."
type: docs
weight: 900
url: /ru/cpp/aspose.font.ttftables/ttfhmtxtable/
---
## TtfHmtxTable class


Представляет таблицу \"hmtx\" TTF [Font](../../aspose.font/font/) файла.

```cpp
class TtfHmtxTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Nested classes

* Class [LongHorMetric](./longhormetric/)
* Class [MetricList](./metriclist/)
## Методы

| Метод | Описание |
| --- | --- |
| [get_AdditionalAdvanceWidth](./get_additionaladvancewidth/)() | В таблице hmtx могут быть случаи, когда общее количество глифов не равно hhea.numberOfHMetrics. Для этих случаев таблица hmtx содержит дополнительный массив 'leftSideBearing', соответствующий свойству [LeftSidebearings](../). Однако глифы с индексами от hhea.numOfLongHorMetrics до maxp.numGlyphs также имеют ширины. И эти ширины в соответствии со спецификацией для таблицы hmtx имеют такие значения: \"Здесь advanceWidth считается одинаковым с advanceWidth последней записи выше\". |
| [get_HMetrics](./get_hmetrics/)() | Получает горизонтальные метрики. |
| [get_LeftSidebearings](./get_leftsidebearings/)() | Получает левый отступ. |
| static [get_Tag](./get_tag/)() | Получает тег таблицы. |
## См. также

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
