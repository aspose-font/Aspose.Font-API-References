---
title: "Enumeración TtfGaspTable.RangeGaspBehaviorFlags"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Enumeración Aspose.Font.TtfTables.TtfGaspTableRangeGaspBehaviorFlags. Banderas que describen el comportamiento deseado del rasterizador"
type: docs
weight: 1110
url: /es/net/aspose.font.ttftables/ttfgasptable.rangegaspbehaviorflags/
---
## TtfGaspTable.RangeGaspBehaviorFlags enumeration

Banderas que describen el comportamiento deseado del rasterizador.

```csharp
[Flags]
public enum RangeGaspBehaviorFlags : ushort
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| neither | `0` | Opcional para tamaños muy grandes, típicamente ppem&gt;2048 |
| GASP_GRIDFIT | `1` | Usar ajuste de cuadrícula |
| GASP_DOGRAY | `2` | Usar renderizado en escala de grises |
| GASP_SYMMETRIC_GRIDFIT | `4` | Usar ajuste de cuadrícula con suavizado simétrico ClearType Solo compatible con la versión 1 'gasp' |
| GASP_SYMMETRIC_SMOOTHING | `8` | Usar suavizado a lo largo de múltiples ejes con ClearType® Solo compatible con la versión 1 'gasp' |
| Reserved | `FFF0` | Banderas reservadas — establecer a 0 |

### Ver también

* class [TtfGaspTable](../ttfgasptable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


