---
title: "TtfHmtxTable.AdditionalAdvanceWidth"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Propiedad TtfHmtxTable. En la tabla hmtx pueden existir casos en los que el número total de glifos no sea igual a hhea.numberOfHMetrics. Para estos casos la tabla hmtx contiene una matriz adicional leftSideBearing que corresponde a la propiedad LeftSidebearings. Pero los glifos con índices desde hhea.numOfLongHorMetrics hasta maxp.numGlyphs también tienen anchuras. Y estas anchuras, de acuerdo con la especificación de la tabla hmtx, tienen los siguientes valores. Aquí se asume que advanceWidth es el mismo que el advanceWidth de la última entrada anterior."
type: docs
weight: 10
url: /es/net/aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/
---
## TtfHmtxTable.AdditionalAdvanceWidth property

En la tabla hmtx pueden existir casos en los que el número total de glifos no sea igual a hhea.numberOfHMetrics. Para estos casos la tabla hmtx contiene una matriz adicional 'leftSideBearing' que corresponde a la propiedad [`LeftSidebearings`](../leftsidebearings/). Pero los glifos con índices desde hhea.numOfLongHorMetrics hasta maxp.numGlyphs también tienen anchuras. Y estas anchuras, de acuerdo con la especificación de la tabla hmtx, tienen los siguientes valores: "Aquí se asume que advanceWidth es el mismo que el advanceWidth de la última entrada anterior".

```csharp
public ushort AdditionalAdvanceWidth { get; }
```

### Ver también

* class [TtfHmtxTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


