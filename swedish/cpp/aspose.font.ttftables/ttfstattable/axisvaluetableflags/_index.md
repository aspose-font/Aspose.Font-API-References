---
title: "Aspose::Font::TtfTables::TtfStatTable::AxisValueTableFlags enum"
linktitle: "AxisValueTableFlags"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfStatTable::AxisValueTableFlags enum. Anger flaggor för axelvärdestabell i C++."
type: docs
weight: 1200
url: /sv/cpp/aspose.font.ttftables/ttfstattable/axisvaluetableflags/
---
## AxisValueTableFlags enum


Anger flaggor för axelvärdestabell.

```cpp
enum class AxisValueTableFlags : uint16_t
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| OlderSiblingFontAttribute | n/a | Om den är angiven ger denna axelvärdestabell axelvärdesinformation som är tillämplig på andra teckensnitt inom samma teckensnittsfamilj. Detta används om de andra teckensnitten släpptes tidigare och inte innehöll information om värden för någon axel. Om nyare versioner av de andra teckensnitten själva innehåller informationen och är närvarande, ignoreras denna tabell. |
| ElidableAxisValueName | n/a | Om den är angiven indikerar den att axelvärdet representerar det “normala” värdet för axeln och kan utelämnas när namnsträngar komponeras. |
| Reserverad | n/a | Reserverad för framtida bruk. |

## Se även

* Class [TtfStatTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
