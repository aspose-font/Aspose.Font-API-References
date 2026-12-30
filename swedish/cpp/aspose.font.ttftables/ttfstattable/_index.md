---
title: "Aspose::Font::TtfTables::TtfStatTable-klass"
linktitle: "TtfStatTable"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfStatTable-klass. Representerar Style Attributes Table (STAT) för OpenType-typsnittet i C++."
type: docs
weight: 1700
url: /sv/cpp/aspose.font.ttftables/ttfstattable/
---
## TtfStatTable class


Representerar Style Attributes Table(STAT) i OpenType‑fonten.

```cpp
class TtfStatTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Nested classes

* Class [AxisRecord](./axisrecord/)
* Class [AxisValue](./axisvalue/)
* Class [AxisValueTableBase](./axisvaluetablebase/)
* Class [AxisValueTableFormat1](./axisvaluetableformat1/)
* Class [AxisValueTableFormat2](./axisvaluetableformat2/)
* Class [AxisValueTableFormat3](./axisvaluetableformat3/)
* Class [AxisValueTableFormat4](./axisvaluetableformat4/)
## Enums

| Enum | Beskrivning |
| --- | --- |
| [AxisValueTableFlags](./axisvaluetableflags/) | Anger flaggor för axelvärdestabell. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [AddAxisRecord](./addaxisrecord/)(const System::SharedPtr\<TtfStatTable::AxisRecord\>\&) | Lägger till en Axis Record-struktur i tabellen. |
| [AddAxisValueTable](./addaxisvaluetable/)(const System::SharedPtr\<TtfStatTable::AxisValueTableBase\>\&) | Lägger till en Axis Value Table-struktur i tabellen. |
| [ClearAxisRecords](./clearaxisrecords/)() | Tar bort alla axis-poster från tabellen. |
| [ClearAxisValueTables](./clearaxisvaluetables/)() | Tar bort alla axis value tables från tabellen. |
| [get_AxisRecords](./get_axisrecords/)() | Returnerar designaxlar-array. Axes array är en array av strukturer av typen Axis Record. Spec: axis-posten ger information om en enskild designaxel. |
| [get_AxisValueCount](./get_axisvaluecount/)() | Returnerar antalet axis value tables. |
| [get_AxisValueTables](./get_axisvaluetables/)() | Returnerar en array av Axis Value Tables. Spec: Axis Value Tables tillhandahåller detaljer om ett specifikt stil-attributvärde på någon specifik axel av designvariation, eller en kombination av design-variationsaxelvärden, och förhållandet mellan dessa värden och etiketter som används som element i underfamiljenamn. |
| [get_DesignAxisCount](./get_designaxiscount/)() | Returnerar antalet axis-poster. Spec: i ett teckensnitt med en 'fvar'-tabell måste detta värde vara större än eller lika med axisCount-värdet i 'fvar'-tabellen. I alla teckensnitt måste det vara större än noll om axisValueCount är större än noll. |
| [get_ElidedFallbackName](./get_elidedfallbackname/)() | Spec: Namn som används som reserv när projektion av namn till en viss teckensnittmodell ger ett underfamiljenamn som endast innehåller utelämningsbara element. |
| [get_ElidedFallbackNameId](./get_elidedfallbacknameid/)() | Spec: Namn-ID som används som reserv när projektion av namn till en viss teckensnittmodell ger ett underfamiljenamn som endast innehåller utelämningsbara element. |
| static [get_Tag](./get_tag/)() | Hämtar tabelltagg. |
## Se även

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
