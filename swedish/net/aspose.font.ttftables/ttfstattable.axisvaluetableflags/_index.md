---
title: "Enum TtfStatTable.AxisValueTableFlags"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfTables.TtfStatTableAxisValueTableFlags‑enum. Specificerar flaggor för axis value table"
type: docs
weight: 1380
url: /sv/net/aspose.font.ttftables/ttfstattable.axisvaluetableflags/
---
## TtfStatTable.AxisValueTableFlags enumeration

Specificerar flaggor för axis value table

```csharp
[Flags]
public enum AxisValueTableFlags : ushort
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| OlderSiblingFontAttribute | `1` | Om den är inställd, tillhandahåller denna axis value table axelvärdesinformation som är tillämplig på andra teckensnitt inom samma teckensnittsfamilj. Detta används om de andra teckensnitten släpptes tidigare och inte inkluderade information om värden för någon axel. Om nyare versioner av de andra teckensnitten själva innehåller informationen och är närvarande, ignoreras denna tabell. |
| ElidableAxisValueName | `2` | Om den är inställd indikerar den att axelvärdet representerar det “normala” värdet för axeln och kan utelämnas när namnsträngar komponeras. |
| Reserved | `FFFC` | Reserverad för framtida bruk |

### Se även

* class [TtfStatTable](../ttfstattable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


