---
title: "Clase TtfMaxpTable"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Aspose.Font.TtfTables.TtfMaxpTable clase. Representa la tabla maxp del archivo de fuente TTF."
type: docs
weight: 1210
url: /es/net/aspose.font.ttftables/ttfmaxptable/
---
## TtfMaxpTable class

Representa la tabla "maxp" del archivo de fuente TTF.

```csharp
public class TtfMaxpTable : TtfTableBase
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [MaxComponentContours](../../aspose.font.ttftables/ttfmaxptable/maxcomponentcontours/) { get; } | Obtiene uint16 maxComponentContours contornos en glifo compuesto. |
| [MaxComponentDepth](../../aspose.font.ttftables/ttfmaxptable/maxcomponentdepth/) { get; } | Obtiene uint16 maxComponentDepth niveles de recursión, establecido en 0 si la fuente solo tiene glifos simples. |
| [MaxComponentElements](../../aspose.font.ttftables/ttfmaxptable/maxcomponentelements/) { get; } | Obtiene uint16 maxComponentElements número de glifos referenciados en el nivel superior. |
| [MaxComponentPoints](../../aspose.font.ttftables/ttfmaxptable/maxcomponentpoints/) { get; } | Obtiene uint16 maxComponentPoints puntos en glifo compuesto. |
| [MaxContours](../../aspose.font.ttftables/ttfmaxptable/maxcontours/) { get; } | Obtiene uint16 maxContours contornos en glifo no compuesto. |
| [MaxFunctionDefs](../../aspose.font.ttftables/ttfmaxptable/maxfunctiondefs/) { get; } | Obtiene uint16 maxFunctionDefs número de FDEFs. |
| [MaxInstructionDefs](../../aspose.font.ttftables/ttfmaxptable/maxinstructiondefs/) { get; } | Obtiene uint16 maxInstructionDefs número de IDEFs. |
| [MaxPoints](../../aspose.font.ttftables/ttfmaxptable/maxpoints/) { get; } | Obtiene uint16 maxPoints puntos en glifo no compuesto. |
| [MaxSizeOfInstructions](../../aspose.font.ttftables/ttfmaxptable/maxsizeofinstructions/) { get; } | Obtiene uint16 maxSizeOfInstructions recuento de bytes para instrucciones de glifo. |
| [MaxStackElements](../../aspose.font.ttftables/ttfmaxptable/maxstackelements/) { get; } | Obtiene uint16 maxStackElements profundidad máxima de la pila. |
| [MaxStorage](../../aspose.font.ttftables/ttfmaxptable/maxstorage/) { get; } | Obtiene uint16 maxStorage número de ubicaciones del Área de Almacenamiento. |
| [MaxTwilightPoints](../../aspose.font.ttftables/ttfmaxptable/maxtwilightpoints/) { get; } | Obtiene uint16 maxTwilightPoints puntos usados en la Zona Crepuscular (Z0). |
| [MaxZones](../../aspose.font.ttftables/ttfmaxptable/maxzones/) { get; } | Obtiene uint16 maxZones establecido en 2. |
| [NumGlyphs](../../aspose.font.ttftables/ttfmaxptable/numglyphs/) { get; } | Obtiene uint16 numGlyphs el número de glifos en la Fuente. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtiene el desplazamiento desde el comienzo de sfnt. |
| [TableVersion](../../aspose.font.ttftables/ttfmaxptable/tableversion/) { get; } | Obtiene la versión del formato. Use las propiedades MajorNumber y MinorNUmber del objeto [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) en notación hexadecimal para detectar la versión utilizada. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referencia al repositorio de tablas TTF. |
| [Version](../../aspose.font.ttftables/ttfmaxptable/version/) { get; } | Obtiene la versión fija 0x00010000 si (versión 1.0). Obsoleto, use la propiedad [`TableVersion`](./tableversion/) en su lugar. |
| static [Tag](../../aspose.font.ttftables/ttfmaxptable/tag/) { get; } | Obtiene la etiqueta de la tabla. |

### Ver también

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


