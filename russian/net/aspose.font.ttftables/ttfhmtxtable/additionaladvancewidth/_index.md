---
title: "TtfHmtxTable.AdditionalAdvanceWidth"
second_title: "Справочник API Aspose.Font для .NET"
description: "Свойство TtfHmtxTable. В таблице hmtx могут быть случаи, когда общее количество глифов не равно hhea.numberOfHMetrics. Для этих случаев таблица hmtx содержит дополнительный массив leftSideBearing, соответствующий свойству LeftSidebearings. Однако глифы с индексами от hhea.numOfLongHorMetrics до maxp.numGlyphs также имеют ширины. И эти ширины в соответствии со спецификацией таблицы hmtx имеют такие значения. Здесь предполагается, что advanceWidth равен advanceWidth последней записи выше."
type: docs
weight: 10
url: /ru/net/aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/
---
## TtfHmtxTable.AdditionalAdvanceWidth property

В таблице hmtx могут быть случаи, когда общее количество глифов не равно hhea.numberOfHMetrics. Для этих случаев таблица hmtx содержит дополнительный массив 'leftSideBearing', соответствующий свойству [`LeftSidebearings`](../leftsidebearings/). Однако глифы с индексами от hhea.numOfLongHorMetrics до maxp.numGlyphs также имеют ширины. И эти ширины в соответствии со спецификацией таблицы hmtx имеют такие значения: "Здесь предполагается, что advanceWidth равен advanceWidth последней записи выше".

```csharp
public ushort AdditionalAdvanceWidth { get; }
```

### См. также

* class [TtfHmtxTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


