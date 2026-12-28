---
title: "Klasse TtfStatTable"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TtfTables.TtfStatTable class. Stellt die Style Attributes TableSTAT der OpenType-Schriftart dar."
type: docs
weight: 1340
url: /de/net/aspose.font.ttftables/ttfstattable/
---
## TtfStatTable class

Stellt die Style Attributes Table (STAT) der OpenType-Schriftart dar.

```csharp
public class TtfStatTable : TtfTableBase
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AxisRecords](../../aspose.font.ttftables/ttfstattable/axisrecords/) { get; } | Gibt das Design-Achsen-Array zurück. Das Achsen-Array ist ein Array von Strukturen des Typs Axis Record. Spezifikation: Der Achsen‑Record liefert Informationen über eine einzelne Design‑Achse. |
| [AxisValueCount](../../aspose.font.ttftables/ttfstattable/axisvaluecount/) { get; } | Gibt die Anzahl der Achsenwerttabellen zurück. |
| [AxisValueTables](../../aspose.font.ttftables/ttfstattable/axisvaluetables/) { get; } | Gibt ein Array von Achsenwerttabellen zurück. Spezifikation: Achsenwerttabellen liefern Details zu einem bestimmten Stil‑Attributwert auf einer bestimmten Achse der Designvariation oder einer Kombination von Designvariations‑Achsenwerten und zur Beziehung dieser Werte zu Bezeichnungen, die als Elemente in Subfamiliennamen verwendet werden. |
| [DesignAxisCount](../../aspose.font.ttftables/ttfstattable/designaxiscount/) { get; } | Gibt die Anzahl der Achsen‑Datensätze zurück. Spezifikation: In einer Schrift mit einer 'fvar'-Tabelle muss dieser Wert größer oder gleich dem axisCount‑Wert in der 'fvar'-Tabelle sein. In allen Schriften muss er größer als null sein, wenn axisValueCount größer als null ist. |
| [ElidedFallbackName](../../aspose.font.ttftables/ttfstattable/elidedfallbackname/) { get; } | Spezifikation: Name, der als Rückfall verwendet wird, wenn die Projektion von Namen in ein bestimmtes Schriftmodell einen Subfamiliennamen erzeugt, der nur entfernbare Elemente enthält. |
| [ElidedFallbackNameId](../../aspose.font.ttftables/ttfstattable/elidedfallbacknameid/) { get; } | Spezifikation: Namens‑ID, die als Rückfall verwendet wird, wenn die Projektion von Namen in ein bestimmtes Schriftmodell einen Subfamiliennamen erzeugt, der nur entfernbare Elemente enthält. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ermittelt den Offset vom Anfang von sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Verweis auf das TTF-Tabellen-Repository. |
| static [Tag](../../aspose.font.ttftables/ttfstattable/tag/) { get; } | Ermittelt den Tabellen-Tag. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AddAxisRecord](../../aspose.font.ttftables/ttfstattable/addaxisrecord/)(AxisRecord) | Fügt der Tabelle eine Achsen‑Datensatzstruktur hinzu. |
| [AddAxisValueTable](../../aspose.font.ttftables/ttfstattable/addaxisvaluetable/)(AxisValueTableBase) | Fügt der Tabelle eine Achsenwerttabellen‑Struktur hinzu. |
| [ClearAxisRecords](../../aspose.font.ttftables/ttfstattable/clearaxisrecords/)() | Entfernt alle Achsen‑Datensätze aus der Tabelle. |
| [ClearAxisValueTables](../../aspose.font.ttftables/ttfstattable/clearaxisvaluetables/)() | Entfernt alle Achsenwerttabellen aus der Tabelle. |

## Weitere Mitglieder

| Name | Beschreibung |
| --- | --- |
| class [AxisRecord](../../aspose.font.ttftables/ttfstattable.axisrecord) | Stellt die Achsen‑Datensatzstruktur dar. Spezifikation: Der Achsen‑Datensatz liefert Informationen über eine einzelne Design‑Achse. |
| class [AxisValue](../../aspose.font.ttftables/ttfstattable.axisvalue) | Stellt den AxisValue‑Datensatz dar. |
| abstract class [AxisValueTableBase](../../aspose.font.ttftables/ttfstattable.axisvaluetablebase) | Basisklasse für die Achsenwerttabellen‑Struktur. Spezifikation: Achsenwerttabellen liefern Details zu einem bestimmten Stil‑Attributwert auf einer bestimmten Achse der Designvariation oder einer Kombination von Designvariations‑Achsenwerten und zur Beziehung dieser Werte zu Bezeichnungen, die als Elemente in Subfamiliennamen verwendet werden. |
| [Flags] enum [AxisValueTableFlags](../../aspose.font.ttftables/ttfstattable.axisvaluetableflags) | Gibt Achsenwerttabellen‑Flags an |
| class [AxisValueTableFormat1](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat1) | Stellt das Achsenwerttabellen‑Format 1 dar |
| class [AxisValueTableFormat2](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat2) | Stellt das Achsenwert-Tabellenformat 2 dar. |
| class [AxisValueTableFormat3](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat3) | Stellt das Achsenwerttabellenformat 3 dar |
| class [AxisValueTableFormat4](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat4) | Stellt das Achsenwerttabellen‑Format 4 dar |

### Siehe auch

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


