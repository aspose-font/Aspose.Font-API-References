---
title: "Clase TtfPostTable"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.TtfTables.TtfPostTable. Representa la tabla post del archivo de fuente TTF"
type: docs
weight: 1320
url: /es/net/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class

Representa la tabla "post" del archivo de fuente TTF.

```csharp
public class TtfPostTable : TtfTableBase
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Format](../../aspose.font.ttftables/ttfposttable/format/) { get; } | Obtiene el formato fijo (versión) de esta tabla. Obsoleto, use la propiedad [`TableFormat`](./tableformat/) |
| [HasNoPostScriptNames](../../aspose.font.ttftables/ttfposttable/hasnopostscriptnames/) { get; } | Indica que no se proporciona información de nombre PostScript para los glifos en este archivo de fuente. |
| [IsFixedPitch](../../aspose.font.ttftables/ttfposttable/isfixedpitch/) { get; } | Obtiene uint32 isFixedPitch. 0 si la fuente tiene espaciado proporcional, distinto de cero si la fuente no tiene espaciado proporcional (es decir, monoespaciada). |
| [ItalicAngle](../../aspose.font.ttftables/ttfposttable/italicangle/) { get; } | Obtiene el ángulo italicAngle fijo. Ángulo en grados. |
| [MaxMemType1](../../aspose.font.ttftables/ttfposttable/maxmemtype1/) { get; } | Obtiene uint32 maxMemType1 Uso máximo de memoria cuando una fuente TrueType se descarga como una fuente Type 1. |
| [MaxMemType42](../../aspose.font.ttftables/ttfposttable/maxmemtype42/) { get; } | Obtiene uint32 maxMemType42 Uso máximo de memoria cuando una fuente TrueType se descarga como una fuente Type 42. |
| [MinMemType1](../../aspose.font.ttftables/ttfposttable/minmemtype1/) { get; } | Obtiene uint32 minMemType1 Uso mínimo de memoria cuando una fuente TrueType se descarga como una fuente Type 1. |
| [MinMemType42](../../aspose.font.ttftables/ttfposttable/minmemtype42/) { get; } | Obtiene uint32 minMemType42 Uso mínimo de memoria cuando una fuente TrueType se descarga como una fuente Type 42. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtiene el desplazamiento desde el comienzo de sfnt. |
| [TableFormat](../../aspose.font.ttftables/ttfposttable/tableformat/) { get; } | Obtiene el formato fijo (versión) de esta tabla. Use las propiedades MajorNumber y MinorNUmber del objeto [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) en notación hexadecimal para detectar la versión utilizada. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referencia al repositorio de tablas TTF. |
| [UnderlinePosition](../../aspose.font.ttftables/ttfposttable/underlineposition/) { get; } | Obtiene el valor de FWord underlinePosition. |
| [UnderlineThickness](../../aspose.font.ttftables/ttfposttable/underlinethickness/) { get; } | Obtiene el valor de FWord underlineThickness. |
| static [Tag](../../aspose.font.ttftables/ttfposttable/tag/) { get; } | Obtiene la etiqueta de la tabla. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [GetAllGlyphIndexesForGlyphName](../../aspose.font.ttftables/ttfposttable/getallglyphindexesforglyphname/)(string) | Obtiene la matriz de índices de glifos por nombre de glifo |
| [GetGlyphIndex](../../aspose.font.ttftables/ttfposttable/getglyphindex/)(string) | Obtiene el índice del glifo por nombre de glifo. |
| [GetGlyphName](../../aspose.font.ttftables/ttfposttable/getglyphname/)(uint) | Obtiene el nombre del glifo por índice de glifo. |

### Ver también

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


