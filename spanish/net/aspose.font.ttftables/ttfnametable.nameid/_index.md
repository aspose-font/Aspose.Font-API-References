---
title: "Enumeración TtfNameTable.NameId"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Aspose.Font.TtfTables.TtfNameTableNameId enumeración. Representa NameId."
type: docs
weight: 1270
url: /es/net/aspose.font.ttftables/ttfnametable.nameid/
---
## TtfNameTable.NameId enumeration

Representa NameId.

```csharp
public enum NameId : ushort
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| CopyrightNotice | `0` | 0 Aviso de derechos de autor. |
| FontFamily | `1` | 1 Familia de fuente. Esta cadena es el nombre de la familia de fuentes que el usuario ve en plataformas Macintosh. |
| FontSubfamily | `2` | 2 Subfamilia de fuente. Esta cadena es la familia de fuentes que el usuario ve en plataformas Macintosh. |
| UniqueFontId | `3` | 3 Identificación única de subfamilia (especificación de Apple). 3 Identificador único de fuente (especificación de MS). |
| FullName | `4` | 4 Nombre completo de la fuente. |
| Version | `5` | 5 Versión de la tabla de nombres. |
| PostScriptName | `6` | 6 Nombre PostScript de la fuente. Nota: Una fuente puede tener solo un nombre PostScript y ese nombre debe ser ASCII. |
| TrademarkNotice | `7` | 7 Aviso de marca registrada. |
| ManufacturerName | `8` | 8 Nombre del fabricante. |
| DesignerName | `9` | 9 Diseñador; nombre del diseñador del tipo de letra. |
| Description | `10` | 10 Descripción; descripción del tipo de letra. Puede contener información de revisión, recomendaciones de uso, historia, características, etc. |
| UrlVendor | `11` | 11 URL del proveedor de la fuente (con protocolo, p.ej., http://, ftp://). Si se incrusta un número de serie único en la URL, puede usarse para registrar la fuente. |
| UrlDesigner | `12` | 12 URL del diseñador de la fuente (con protocolo, p.ej., http://, ftp://) |
| LicenseDescription | `13` | 13 Descripción de la licencia; descripción de cómo puede usarse legalmente la fuente, o diferentes ejemplos de escenarios de uso con licencia. Este campo debe redactarse en lenguaje claro, no en jerga legal. |
| LicenseInfoUrl | `14` | 14 URL de información de la licencia, donde se puede encontrar información adicional de licenciamiento. |
| PreferredFamily | `16` | 15 Reservado 16 Familia preferida (solo Windows); en Windows, el nombre de la familia se muestra en el menú de fuentes; el nombre de la subfamilia se presenta como el nombre de estilo. Por razones históricas, las familias de fuentes han contenido un máximo de cuatro estilos, pero los diseñadores de fuentes pueden agrupar más de cuatro fuentes en una sola familia. Los ID de Familia preferida y Subfamilia preferida permiten a los diseñadores de fuentes incluir los agrupamientos de familia/subfamilia preferidos. Estos ID solo están presentes si son diferentes de los ID 1 y 2. |
| PreferredSubfamily | `17` | 17 Subfamilia preferida (solo Windows); en Windows, el nombre de la familia se muestra en el menú de fuentes; el nombre de la subfamilia se presenta como el nombre de estilo. Por razones históricas, las familias de fuentes han contenido un máximo de cuatro estilos, pero los diseñadores de fuentes pueden agrupar más de cuatro fuentes en una sola familia. Los ID de Familia preferida y Subfamilia preferida permiten a los diseñadores de fuentes incluir los agrupamientos de familia/subfamilia preferidos. Estos ID solo están presentes si son diferentes de los ID 1 y 2. |
| CompatibleFull | `18` | 18 Completo compatible (solo Macintosh); en Macintosh, el nombre del menú se construye usando el recurso de fuente. Esto suele coincidir con el Nombre completo. Si deseas que el nombre de la fuente aparezca diferente al Nombre completo, puedes insertar el Nombre completo compatible en el ID 18. Este nombre no lo usa el propio Mac OS, pero puede ser usado por desarrolladores de aplicaciones (p.ej., Adobe). |
| SampleText | `19` | 19 Texto de muestra. Esto puede ser el nombre de la fuente, o cualquier otro texto que el diseñador considere el mejor ejemplo para mostrar cómo se ve la fuente. |
| PostScriptCID | `20` | Su presencia en una fuente indica que el nameID 6 contiene un nombre de fuente PostScript que debe usarse con la invocación “composefont” para activar la fuente en un intérprete PostScript. |
| WwsFamilyName | `21` | Se utiliza para proporcionar un nombre de familia conforme a WWS en caso de que las entradas de los ID 16 y 17 no se ajusten al modelo WWS. |
| WwsSubfamilyName | `22` | Utilizado junto con el ID 21, este ID proporciona un nombre de subfamilia conforme a WWS (reflejando solo atributos de peso, anchura y pendiente) en caso de que las entradas de los ID 16 y 17 no se ajusten al modelo WWS. |
| LightBackground | `23` | Este ID, si se usa en la matriz de etiquetas de paleta de la tabla CPAL, especifica que la paleta de colores correspondiente en la tabla CPAL es adecuada para usar con la fuente al mostrarla sobre un fondo claro como blanco. |
| DarkBackground | `24` | Este ID, si se usa en la matriz de etiquetas de paleta de la tabla CPAL, especifica que la paleta de colores correspondiente en la tabla CPAL es adecuada para usar con la fuente al mostrarla sobre un fondo oscuro como negro. |
| VariationsPostScriptNamePrefix | `25` | Si está presente en una fuente variable, puede usarse como prefijo de familia en el algoritmo de generación de nombres PostScript para fuentes de variación |

### Ver también

* class [TtfNameTable](../ttfnametable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


