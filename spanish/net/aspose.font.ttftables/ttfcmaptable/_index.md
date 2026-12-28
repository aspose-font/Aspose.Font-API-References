---
title: "Clase TtfCMapTable"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.TtfTables.TtfCMapTable. Representa la tabla cmap del archivo de fuente TTF"
type: docs
weight: 1040
url: /es/net/aspose.font.ttftables/ttfcmaptable/
---
## TtfCMapTable class

Representa la tabla "cmap" del archivo de fuente TTF.

```csharp
public class TtfCMapTable : TtfTableBase
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtiene el desplazamiento desde el comienzo de sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referencia al repositorio de tablas TTF. |
| static [Tag](../../aspose.font.ttftables/ttfcmaptable/tag/) { get; } | Obtiene la etiqueta de la tabla. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [FindUnicodeTable](../../aspose.font.ttftables/ttfcmaptable/findunicodetable/)() | Busca y devuelve el CMap Unicode. Si hay un CMap ucs-4, lo devuelve primero; de lo contrario, devuelve cualquier CMap Unicode que pueda encontrar. |
| [GetAllSubtables](../../aspose.font.ttftables/ttfcmaptable/getallsubtables/)() | Devuelve todas las subtablas de la tabla CMap. |
| [GetPlatformTables](../../aspose.font.ttftables/ttfcmaptable/getplatformtables/)(ushort, ushort) | Devuelve las subtablas CMap para planformId y platformSpecificId. |

## Otros miembros

| Nombre | Descripción |
| --- | --- |
| abstract class [TtfCMapSubtableDescription](../../aspose.font.ttftables/ttfcmaptable.ttfcmapsubtabledescription) | Proporciona información breve sobre la subtabla CMap. |

### Ver también

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


