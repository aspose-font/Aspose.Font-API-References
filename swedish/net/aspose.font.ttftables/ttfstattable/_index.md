---
title: "Klass TtfStatTable"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfTables.TtfStatTable klass. Representerar Style Attributes TableSTAT för OpenType-typsnittet"
type: docs
weight: 1340
url: /sv/net/aspose.font.ttftables/ttfstattable/
---
## TtfStatTable class

Representerar Style Attributes Table(STAT) för OpenType-typsnittet.

```csharp
public class TtfStatTable : TtfTableBase
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AxisRecords](../../aspose.font.ttftables/ttfstattable/axisrecords/) { get; } | Returnerar designaxlar-array. Axlar-array är en array av strukturer av typen Axis Record. Spec: axelposten ger information om en enskild designaxel. |
| [AxisValueCount](../../aspose.font.ttftables/ttfstattable/axisvaluecount/) { get; } | Returnerar antalet axelvärdestabeller. |
| [AxisValueTables](../../aspose.font.ttftables/ttfstattable/axisvaluetables/) { get; } | Returnerar en array av Axis Value Tables. Spec: Axis Value Tables tillhandahåller detaljer om ett specifikt stilattributvärde på någon specifik axel av designvariation, eller en kombination av designvariationsaxelvärden, och förhållandet mellan dessa värden och etiketter som används som element i underfamiljenamn. |
| [DesignAxisCount](../../aspose.font.ttftables/ttfstattable/designaxiscount/) { get; } | Returnerar antalet axelposter. Spec: i ett teckensnitt med en 'fvar'-tabell måste detta värde vara större än eller lika med axisCount‑värdet i 'fvar'-tabellen. I alla teckensnitt måste det vara större än noll om axisValueCount är större än noll. |
| [ElidedFallbackName](../../aspose.font.ttftables/ttfstattable/elidedfallbackname/) { get; } | Spec: Namn som används som reserv när projektion av namn till en viss teckensnittmodell ger ett underfamiljenamn som endast innehåller borttagbara element. |
| [ElidedFallbackNameId](../../aspose.font.ttftables/ttfstattable/elidedfallbacknameid/) { get; } | Spec: Namn‑ID som används som reserv när projektion av namn till en viss teckensnittmodell ger ett underfamiljenamn som endast innehåller borttagbara element. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Hämtar förskjutning från början av sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referens till TTF-tabellarkiv. |
| static [Tag](../../aspose.font.ttftables/ttfstattable/tag/) { get; } | Hämtar tabelltagg. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddAxisRecord](../../aspose.font.ttftables/ttfstattable/addaxisrecord/)(AxisRecord) | Lägger till en Axis Record‑struktur i tabellen. |
| [AddAxisValueTable](../../aspose.font.ttftables/ttfstattable/addaxisvaluetable/)(AxisValueTableBase) | Lägger till en Axis Value Table‑struktur i tabellen. |
| [ClearAxisRecords](../../aspose.font.ttftables/ttfstattable/clearaxisrecords/)() | Tar bort alla axelposter från tabellen. |
| [ClearAxisValueTables](../../aspose.font.ttftables/ttfstattable/clearaxisvaluetables/)() | Tar bort alla Axis Value Tables från tabellen. |

## Övriga medlemmar

| Namn | Beskrivning |
| --- | --- |
| class [AxisRecord](../../aspose.font.ttftables/ttfstattable.axisrecord) | Representerar Axis Record‑struktur. Spec: axelposten tillhandahåller information om en enskild designaxel. |
| class [AxisValue](../../aspose.font.ttftables/ttfstattable.axisvalue) | Representerar AxisValue‑post. |
| abstract class [AxisValueTableBase](../../aspose.font.ttftables/ttfstattable.axisvaluetablebase) | Basisklass för Axis Value Table‑struktur. Spec: Axis Value Tables tillhandahåller detaljer om ett specifikt stilattributvärde på någon specifik axel av designvariation, eller en kombination av designvariationsaxelvärden, och förhållandet mellan dessa värden och etiketter som används som element i underfamiljenamn. |
| [Flags] enum [AxisValueTableFlags](../../aspose.font.ttftables/ttfstattable.axisvaluetableflags) | Specificerar flaggor för axis value table |
| class [AxisValueTableFormat1](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat1) | Representerar format 1 för Axis value table |
| class [AxisValueTableFormat2](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat2) | Representerar axelvärdestabell format 2 |
| class [AxisValueTableFormat3](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat3) | Representerar Axelvärdestabell format 3 |
| class [AxisValueTableFormat4](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat4) | Representerar format 4 för Axis value table |

### Se även

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


