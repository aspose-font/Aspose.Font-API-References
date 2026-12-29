---
title: "Clase TtfStatTable"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Aspose.Font.TtfTables.TtfStatTable class. Representa la tabla Style Attributes TableSTAT de la fuente OpenType"
type: docs
weight: 1340
url: /es/net/aspose.font.ttftables/ttfstattable/
---
## TtfStatTable class

Representa la tabla Style Attributes Table(STAT) de la fuente OpenType.

```csharp
public class TtfStatTable : TtfTableBase
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AxisRecords](../../aspose.font.ttftables/ttfstattable/axisrecords/) { get; } | Devuelve la matriz de ejes de diseño. La matriz de ejes es una matriz de estructuras del tipo Axis Record. Especificación: el registro de eje proporciona información sobre un solo eje de diseño. |
| [AxisValueCount](../../aspose.font.ttftables/ttfstattable/axisvaluecount/) { get; } | Devuelve el número de tablas de valores de eje. |
| [AxisValueTables](../../aspose.font.ttftables/ttfstattable/axisvaluetables/) { get; } | Devuelve una matriz de Axis Value Tables. Especificación: Axis Value Tables proporcionan detalles respecto a un valor de atributo de estilo específico en algún eje específico de variación de diseño, o una combinación de valores de eje de variación de diseño, y la relación de esos valores con etiquetas usadas como elementos en nombres de subfamilia. |
| [DesignAxisCount](../../aspose.font.ttftables/ttfstattable/designaxiscount/) { get; } | Devuelve el número de registros de eje. Especificación: en una fuente con una tabla 'fvar', este valor debe ser mayor o igual que el valor axisCount en la tabla 'fvar'. En todas las fuentes, debe ser mayor que cero si axisValueCount es mayor que cero. |
| [ElidedFallbackName](../../aspose.font.ttftables/ttfstattable/elidedfallbackname/) { get; } | Especificación: Nombre usado como alternativa cuando la proyección de nombres en un modelo de fuente particular produce un nombre de subfamilia que contiene solo elementos elidibles. |
| [ElidedFallbackNameId](../../aspose.font.ttftables/ttfstattable/elidedfallbacknameid/) { get; } | Especificación: ID de nombre usado como alternativa cuando la proyección de nombres en un modelo de fuente particular produce un nombre de subfamilia que contiene solo elementos elidibles. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtiene el desplazamiento desde el comienzo de sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referencia al repositorio de tablas TTF. |
| static [Tag](../../aspose.font.ttftables/ttfstattable/tag/) { get; } | Obtiene la etiqueta de la tabla. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [AddAxisRecord](../../aspose.font.ttftables/ttfstattable/addaxisrecord/)(AxisRecord) | Añade una estructura de Registro de Eje a la tabla. |
| [AddAxisValueTable](../../aspose.font.ttftables/ttfstattable/addaxisvaluetable/)(AxisValueTableBase) | Añade una estructura de Tabla de Valor de Eje a la tabla. |
| [ClearAxisRecords](../../aspose.font.ttftables/ttfstattable/clearaxisrecords/)() | Elimina todos los registros de eje de la tabla. |
| [ClearAxisValueTables](../../aspose.font.ttftables/ttfstattable/clearaxisvaluetables/)() | Elimina todas las tablas de valores de eje de la tabla. |

## Otros miembros

| Nombre | Descripción |
| --- | --- |
| class [AxisRecord](../../aspose.font.ttftables/ttfstattable.axisrecord) | Representa la estructura de Registro de Eje. Especificación: el registro de eje proporciona información sobre un único eje de diseño. |
| class [AxisValue](../../aspose.font.ttftables/ttfstattable.axisvalue) | Representa el registro AxisValue. |
| abstract class [AxisValueTableBase](../../aspose.font.ttftables/ttfstattable.axisvaluetablebase) | Clase base para la estructura de Axis Value Table. Especificación: Axis Value Tables proporcionan detalles respecto a un valor de atributo de estilo específico en algún eje específico de variación de diseño, o una combinación de valores de eje de variación de diseño, y la relación de esos valores con etiquetas usadas como elementos en nombres de subfamilia. |
| [Flags] enum [AxisValueTableFlags](../../aspose.font.ttftables/ttfstattable.axisvaluetableflags) | Especifica los indicadores de tabla de valores de eje. |
| class [AxisValueTableFormat1](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat1) | Representa el formato 1 de tabla de valores de eje. |
| class [AxisValueTableFormat2](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat2) | Representa el formato 2 de la tabla de valores de eje |
| class [AxisValueTableFormat3](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat3) | Representa el formato 3 de la tabla de valores del eje |
| class [AxisValueTableFormat4](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat4) | Representa el formato 4 de tabla de valores de eje. |

### Ver también

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


