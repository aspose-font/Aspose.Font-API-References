---
title: "Enum TtfStatTable.AxisValueTableFlags"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TtfTables.TtfStatTableAxisValueTableFlags Enum. Gibt Achsenwerttabellen‑Flags an"
type: docs
weight: 1380
url: /de/net/aspose.font.ttftables/ttfstattable.axisvaluetableflags/
---
## TtfStatTable.AxisValueTableFlags enumeration

Gibt Achsenwerttabellen‑Flags an

```csharp
[Flags]
public enum AxisValueTableFlags : ushort
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| OlderSiblingFontAttribute | `1` | Wenn gesetzt, liefert diese Achsenwerttabelle Achsenwertinformationen, die für andere Schriften derselben Schriftfamilie gelten. Dies wird verwendet, wenn die anderen Schriften früher veröffentlicht wurden und keine Informationen zu Werten für eine Achse enthielten. Wenn neuere Versionen der anderen Schriften die Informationen selbst enthalten und vorhanden sind, wird diese Tabelle ignoriert. |
| ElidableAxisValueName | `2` | Wenn gesetzt, zeigt dies an, dass der Achsenwert den „normalen“ Wert für die Achse darstellt und beim Zusammenstellen von Namenszeichenketten weggelassen werden kann. |
| Reserved | `FFFC` | Für zukünftige Verwendung reserviert |

### Siehe auch

* class [TtfStatTable](../ttfstattable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


