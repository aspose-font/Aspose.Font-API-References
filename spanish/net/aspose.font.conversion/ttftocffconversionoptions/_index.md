---
title: "Clase TtfToCffConversionOptions"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Conversion.TtfToCffConversionOptions. Representa opciones para convertir una fuente TrueType al formato CFF."
type: docs
weight: 180
url: /es/net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

Representa opciones para convertir una fuente TrueType al formato CFF.

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | El constructor predeterminado. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | Especifica el nombre de la fuente CFF creada al convertir una fuente TrueType a CFF. Si está vacío, se utiliza el nombre de la fuente TrueType original. |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | Especifica si se debe generar una fuente CFF con CID al convertir una fuente TrueType a CFF. Si `true`, se genera una fuente CFF con CID, lo que permite preservar hasta 65 535 glifos de la fuente TrueType original, pero sin información de codificación. Si `false`, se genera una fuente CFF regular, lo que permite preservar la información de codificación, pero limitando el número de glifos codificados a 255. El valor predeterminado es true. |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | Especifica el componente Ordering del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generada. Este valor se usa solo cuando [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) está configurado a `true`. El valor predeterminado es \"Identity\". |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | Especifica el componente Registry del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generada. Este valor se usa solo cuando [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) está configurado a `true`. El valor predeterminado es \"Adobe\". |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | Especifica el componente Supplement del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con CID generada. Este valor se usa solo cuando [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) está configurado a `true`. El valor predeterminado es 0. |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | Estrategia utilizada para actualizar cadenas en la estructura CFF String INDEX al convertir una fuente de TTF a formato CFF. La opción SearchForDuplicates se usa por defecto. |

### Ver también

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


