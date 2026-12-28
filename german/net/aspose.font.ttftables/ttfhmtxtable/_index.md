---
title: "Klasse TtfHmtxTable"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TtfTables.TtfHmtxTable Klasse. Stellt die hmtx‑Tabelle der TTF-Schriftdatei dar"
type: docs
weight: 1150
url: /de/net/aspose.font.ttftables/ttfhmtxtable/
---
## TtfHmtxTable class

Stellt die "hmtx"-Tabelle der TTF-Schriftdatei dar.

```csharp
public class TtfHmtxTable : TtfTableBase
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AdditionalAdvanceWidth](../../aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/) { get; } | Im hmtx‑Tabelle können Fälle auftreten, in denen die Gesamtzahl der Glyphen nicht gleich hhea.numberOfHMetrics ist. Für diese Fälle enthält die hmtx‑Tabelle ein zusätzliches Array ‚leftSideBearing‘, das der Eigenschaft [`LeftSidebearings`](./leftsidebearings/) entspricht. Aber Glyphen mit Indizes von hhea.numOfLongHorMetrics bis maxp.numGlyphs besitzen ebenfalls Breiten. Und diese Breiten haben gemäß der Spezifikation für die hmtx‑Tabelle folgende Werte: "Here the advanceWidth is assumed to be the same as the advanceWidth for the last entry above". |
| [HMetrics](../../aspose.font.ttftables/ttfhmtxtable/hmetrics/) { get; } | Liest horizontale Metriken. |
| [LeftSidebearings](../../aspose.font.ttftables/ttfhmtxtable/leftsidebearings/) { get; } | Liest linke Seitenabstände. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ermittelt den Offset vom Anfang von sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Verweis auf das TTF-Tabellen-Repository. |
| static [Tag](../../aspose.font.ttftables/ttfhmtxtable/tag/) { get; } | Ermittelt den Tabellen-Tag. |

### Siehe auch

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


