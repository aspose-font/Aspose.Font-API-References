---
title: "Класс TtfStatTable"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.TtfTables.TtfStatTable. Представляет таблицу атрибутов стиля TableSTAT OpenType шрифта."
type: docs
weight: 1340
url: /ru/net/aspose.font.ttftables/ttfstattable/
---
## TtfStatTable class

Представляет таблицу атрибутов стиля (STAT) шрифта OpenType.

```csharp
public class TtfStatTable : TtfTableBase
```

## Свойства

| Имя | Описание |
| --- | --- |
| [AxisRecords](../../aspose.font.ttftables/ttfstattable/axisrecords/) { get; } | Возвращает массив осей дизайна. Массив осей представляет собой массив структур типа Axis Record. Спецификация: запись оси предоставляет информацию об одной оси дизайна. |
| [AxisValueCount](../../aspose.font.ttftables/ttfstattable/axisvaluecount/) { get; } | Возвращает количество таблиц значений осей. |
| [AxisValueTables](../../aspose.font.ttftables/ttfstattable/axisvaluetables/) { get; } | Возвращает массив таблиц значений осей. Spec: Таблицы значений осей предоставляют детали относительно конкретного значения атрибута стиля на определённой оси вариации дизайна, либо комбинации значений осей вариации дизайна, и отношения этих значений к меткам, используемым в качестве элементов в названиях подсемей. |
| [DesignAxisCount](../../aspose.font.ttftables/ttfstattable/designaxiscount/) { get; } | Возвращает количество записей осей. Spec: в шрифте с таблицей 'fvar' это значение должно быть больше или равно значению axisCount в таблице 'fvar'. Во всех шрифтах должно быть больше нуля, если axisValueCount больше нуля. |
| [ElidedFallbackName](../../aspose.font.ttftables/ttfstattable/elidedfallbackname/) { get; } | Spec: Имя, используемое как запасное, когда проекция имён в конкретную модель шрифта приводит к названию подсемейства, содержащему только опускаемые элементы. |
| [ElidedFallbackNameId](../../aspose.font.ttftables/ttfstattable/elidedfallbacknameid/) { get; } | Spec: Идентификатор имени, используемый как запасной, когда проекция имён в конкретную модель шрифта приводит к названию подсемейства, содержащему только опускаемые элементы. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Получает смещение от начала sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Ссылка на репозиторий таблиц TTF. |
| static [Tag](../../aspose.font.ttftables/ttfstattable/tag/) { get; } | Получает тег таблицы. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddAxisRecord](../../aspose.font.ttftables/ttfstattable/addaxisrecord/)(AxisRecord) | Добавляет структуру записи оси в таблицу. |
| [AddAxisValueTable](../../aspose.font.ttftables/ttfstattable/addaxisvaluetable/)(AxisValueTableBase) | Добавляет структуру таблицы значений осей в таблицу. |
| [ClearAxisRecords](../../aspose.font.ttftables/ttfstattable/clearaxisrecords/)() | Удаляет все записи осей из таблицы. |
| [ClearAxisValueTables](../../aspose.font.ttftables/ttfstattable/clearaxisvaluetables/)() | Удаляет все таблицы значений осей из таблицы. |

## Другие члены

| Имя | Описание |
| --- | --- |
| class [AxisRecord](../../aspose.font.ttftables/ttfstattable.axisrecord) | Представляет структуру записи оси. Spec: запись оси предоставляет информацию об одной оси дизайна. |
| class [AxisValue](../../aspose.font.ttftables/ttfstattable.axisvalue) | Представляет запись AxisValue. |
| abstract class [AxisValueTableBase](../../aspose.font.ttftables/ttfstattable.axisvaluetablebase) | Базовый класс для структуры таблицы значений осей. Spec: Таблицы значений осей предоставляют детали относительно конкретного значения атрибута стиля на определённой оси вариации дизайна, либо комбинации значений осей вариации дизайна, и отношения этих значений к меткам, используемым в качестве элементов в названиях подсемей. |
| [Flags] enum [AxisValueTableFlags](../../aspose.font.ttftables/ttfstattable.axisvaluetableflags) | Указывает флаги таблицы значений осей |
| class [AxisValueTableFormat1](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat1) | Представляет формат 1 таблицы значений осей |
| class [AxisValueTableFormat2](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat2) | Представляет формат 2 таблицы значений оси. |
| class [AxisValueTableFormat3](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat3) | Представляет формат 3 таблицы значений оси |
| class [AxisValueTableFormat4](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat4) | Представляет формат 4 таблицы значений осей |

### См. также

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


