---
title: "Clase TtfHeadTable"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.TtfTables.TtfHeadTable. Representa la tabla head del archivo de fuente TTF"
type: docs
weight: 1130
url: /es/net/aspose.font.ttftables/ttfheadtable/
---
## TtfHeadTable class

Representa la tabla "head" del archivo de fuente TTF.

```csharp
public class TtfHeadTable : TtfTableBase
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [CheckSumAdjustment](../../aspose.font.ttftables/ttfheadtable/checksumadjustment/) { get; } | Obtiene uint32 checkSumAdjustment. Para calcular: establezca a 0, calcule la suma de verificación para la tabla 'head' y colóquela en el directorio de tablas, sume toda la fuente como uint32, luego almacene B1B0AFBA - suma. La suma de verificación para la tabla 'head' no será incorrecta. Eso está bien. |
| [Created](../../aspose.font.ttftables/ttfheadtable/created/) { get; } | Obtiene longDateTime creado fecha internacional. |
| [Flags](../../aspose.font.ttftables/ttfheadtable/flags/) { get; } | Obtiene uint16 flags. |
| [FontDirectionHint](../../aspose.font.ttftables/ttfheadtable/fontdirectionhint/) { get; } | Obtiene int16 fontDirectionHint. 0 Glifos de dirección mixta; 1 Solo glifos fuertemente de izquierda a derecha; 2 Como 1 pero también contiene neutrales; -1 Solo glifos fuertemente de derecha a izquierda; -2 Como -1 pero también contiene neutrales. |
| [FontRevision](../../aspose.font.ttftables/ttfheadtable/fontrevision/) { get; } | Obtiene fixed fontRevision establecido por el fabricante de la fuente. |
| [GlyphDataFormat](../../aspose.font.ttftables/ttfheadtable/glyphdataformat/) { get; } | Obtiene int16 glyphDataFormat 0 para el formato actual. |
| [IndexToLocFormat](../../aspose.font.ttftables/ttfheadtable/indextolocformat/) { get; } | Obtiene int16 indexToLocFormat 0 para desplazamientos cortos, 1 para largos. |
| [LowestRecPPEM](../../aspose.font.ttftables/ttfheadtable/lowestrecppem/) { get; } | Obtiene uint16 lowestRecPPEM tamaño legible más pequeño en píxeles. |
| [MacStyle](../../aspose.font.ttftables/ttfheadtable/macstyle/) { get; } | Obtiene uint16 macStyle. |
| [MagicNumber](../../aspose.font.ttftables/ttfheadtable/magicnumber/) { get; } | Obtiene uint32 magicNumber establecido a 0x5F0F3CF5. |
| [Modified](../../aspose.font.ttftables/ttfheadtable/modified/) { get; } | Obtiene longDateTime modificado fecha internacional. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtiene el desplazamiento desde el comienzo de sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referencia al repositorio de tablas TTF. |
| [UnitsPerEM](../../aspose.font.ttftables/ttfheadtable/unitsperem/) { get; } | Obtiene uint16 unitsPerEm rango de 64 a 16384. |
| [Version](../../aspose.font.ttftables/ttfheadtable/version/) { get; } | Versión fija 0x00010000 si (versión 1.0). |
| [XMax](../../aspose.font.ttftables/ttfheadtable/xmax/) { get; } | Obtiene FWord xMax para todos los cuadros delimitadores de glifos. |
| [XMin](../../aspose.font.ttftables/ttfheadtable/xmin/) { get; } | Obtiene FWord xMin para todos los cuadros delimitadores de glifos. |
| [YMax](../../aspose.font.ttftables/ttfheadtable/ymax/) { get; } | Obtiene FWord yMax para todos los cuadros delimitadores de glifos. |
| [YMin](../../aspose.font.ttftables/ttfheadtable/ymin/) { get; } | Obtiene FWord yMin para todos los cuadros delimitadores de glifos. |
| static [Tag](../../aspose.font.ttftables/ttfheadtable/tag/) { get; } | Obtiene la etiqueta de la tabla. |

### Ver también

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


