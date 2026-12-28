---
title: "Clase TtfHmtxTable"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.TtfTables.TtfHmtxTable. Representa la tabla hmtx del archivo de fuente TTF"
type: docs
weight: 1150
url: /es/net/aspose.font.ttftables/ttfhmtxtable/
---
## TtfHmtxTable class

Representa la tabla "hmtx" del archivo de fuente TTF.

```csharp
public class TtfHmtxTable : TtfTableBase
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AdditionalAdvanceWidth](../../aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/) { get; } | En la tabla hmtx pueden existir casos en los que el número total de glifos no sea igual a hhea.numberOfHMetrics. Para estos casos la tabla hmtx contiene una matriz adicional 'leftSideBearing' que corresponde a la propiedad [`LeftSidebearings`](./leftsidebearings/). Pero los glifos con índices desde hhea.numOfLongHorMetrics hasta maxp.numGlyphs también tienen anchos. Y estos anchos, de acuerdo con la especificación de la tabla hmtx, tienen los siguientes valores: "Aquí se asume que advanceWidth es el mismo que el advanceWidth de la última entrada anterior". |
| [HMetrics](../../aspose.font.ttftables/ttfhmtxtable/hmetrics/) { get; } | Obtiene métricas horizontales. |
| [LeftSidebearings](../../aspose.font.ttftables/ttfhmtxtable/leftsidebearings/) { get; } | Obtiene los bearings laterales izquierdos. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtiene el desplazamiento desde el comienzo de sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referencia al repositorio de tablas TTF. |
| static [Tag](../../aspose.font.ttftables/ttfhmtxtable/tag/) { get; } | Obtiene la etiqueta de la tabla. |

### Ver también

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


