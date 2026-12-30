---
title: "Enumeración TtfStatTable.AxisValueTableFlags"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Enumeración Aspose.Font.TtfTables.TtfStatTableAxisValueTableFlags. Especifica los indicadores de tabla de valores de eje."
type: docs
weight: 1380
url: /es/net/aspose.font.ttftables/ttfstattable.axisvaluetableflags/
---
## TtfStatTable.AxisValueTableFlags enumeration

Especifica los indicadores de tabla de valores de eje.

```csharp
[Flags]
public enum AxisValueTableFlags : ushort
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| OlderSiblingFontAttribute | `1` | Si está establecido, esta tabla de valores de eje proporciona información de valor de eje que es aplicable a otras fuentes dentro de la misma familia de fuentes. Se utiliza si las otras fuentes fueron lanzadas antes y no incluían información sobre valores para algún eje. Si versiones más recientes de las otras fuentes incluyen la información por sí mismas y están presentes, entonces esta tabla se ignora. |
| ElidableAxisValueName | `2` | Si está establecido, indica que el valor de eje representa el valor “normal” para el eje y puede omitirse al componer cadenas de nombres. |
| Reserved | `FFFC` | Reservado para uso futuro. |

### Ver también

* class [TtfStatTable](../ttfstattable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


