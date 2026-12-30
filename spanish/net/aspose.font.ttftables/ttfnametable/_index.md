---
title: "Clase TtfNameTable"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.TtfTables.TtfNameTable. Representa la tabla de nombres del archivo de fuente TTF"
type: docs
weight: 1220
url: /es/net/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class

Representa la tabla "name" del archivo de fuente TTF.

```csharp
public class TtfNameTable : TtfTableBase
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtiene el desplazamiento desde el comienzo de sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referencia al repositorio de tablas TTF. |
| static [Tag](../../aspose.font.ttftables/ttfnametable/tag/) { get; } | Obtiene la etiqueta de la tabla. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [AddMultiLanguageNames](../../aspose.font.ttftables/ttfnametable/addmultilanguagenames/)(MultiLanguageString, PlatformId, ushort, NameId) | Extrae todas las cadenas multilingües del objeto *mlNames* pasado y crea la estructura NameRecord correspondiente para cada cadena extraída usando los parámetros pasados *platformId*, *platformSpecificId* y *nameId*. El valor del campo languageID se extrae del objeto *mlNames*. El registro recién creado se añade a la tabla. Si se encuentra un registro que coincide con el recién creado por los campos platformID, platformSpecificID, nameID y langugeId, entonces el registro nuevo no se añadirá y solo se actualizarán los datos de cadena del registro existente. |
| [AddName](../../aspose.font.ttftables/ttfnametable/addname/)(NameId, PlatformId, int, int, string) | Añade una entrada a la tabla. La categoría de datos de cadena a añadir se especifica mediante el parámetro *name*. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords)(PlatformId, ushort) | Elimina todos los registros relacionados con la plataforma especificada |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_1)(PlatformId, ushort, NameId) | Elimina todos los registros relacionados con los parámetros pasados |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_2)(PlatformId, ushort, NameId, ushort) | Elimina el(los) registro(s) relacionado(s) con los parámetros especificados |
| [DeleteRecordsByNameId](../../aspose.font.ttftables/ttfnametable/deleterecordsbynameid/)(NameId) | Elimina todos los registros relacionados con el parámetro nameId pasado |
| [GetAllNameRecords](../../aspose.font.ttftables/ttfnametable/getallnamerecords/)() | Devuelve todas las estructuras [`NameRecord`](../ttfnametable.namerecord/) de la tabla |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid)(NameId) | Devuelve un nombre por nameId. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_1)(NameId, PlatformId) | Devuelve un nombre por nameId usando el identificador de plataforma pasado. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_2)(NameId, PlatformId, ushort) | Devuelve un nombre como objeto del tipo [`MultiLanguageString`](../../aspose.font/multilanguagestring/). El método recopila todas las estructuras NameRecord que coinciden con los parámetros pasados nameId, platformId y platformSpecificId y luego construye el objeto resultante basándose en esta lista de estructuras. |
| [GetNameById](../../aspose.font.ttftables/ttfnametable/getnamebyid/)(NameId) | Devuelve un nombre por nameId si se encuentra, null en caso contrario |
| [GetNameRecordsByNameId](../../aspose.font.ttftables/ttfnametable/getnamerecordsbynameid/)(NameId) | Devuelve todas las estructuras [`NameRecord`](../ttfnametable.namerecord/) cuyo campo NameId es igual al valor *nameId* pasado. Si no se encuentran registros, se devolverá un array vacío. |
| [UpdateName](../../aspose.font.ttftables/ttfnametable/updatename/)(PlatformId, ushort, NameId, ushort, string) | Actualiza el nombre en el(los) registro(s) que están relacionados con la plataforma especificada (combinación de platformId y platformSpecificId), la categoría (nameId) y el idioma (languageId). |
| [UpdateNamesByNameId](../../aspose.font.ttftables/ttfnametable/updatenamesbynameid/)(NameId, string) | Selecciona todos los registros que están relacionados con la categoría lógica de cadena, especificada por el parámetro nameId, y actualiza el campo name (datos de cadena) en esos registros. Los campos relacionados con la plataforma (platformID, Platform-specific encoding ID) y el idioma (Language ID) no se ven afectados por este método. Solo los datos de cadena del nombre se reemplazan por un nuevo nombre. Use este método con precaución, ya que reemplazará los nombres originales para todas las plataformas e idiomas relacionados con nameId. Puede generar conflictos en casos donde los nombres originales tenían valores diferentes, porque la operación de reemplazo cambia todos esos valores por uno único nuevo. Y este nuevo valor puede presentar una inconsistencia lógica con algunas plataformas e idiomas. Este método es útil en casos donde el nombre original tiene una única representación para todas las plataformas e idiomas, por ejemplo, cuando los datos de cadena del nombre están en inglés. |

## Otros miembros

| Nombre | Descripción |
| --- | --- |
| enum [MacLanguageId](../../aspose.font.ttftables/ttfnametable.maclanguageid) | Enumeración de identificadores de idioma de la plataforma Macintosh. |
| enum [MacPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.macplatformspecificid) | Representa la enumeración PlatformSpecificId de la plataforma Macintosh. |
| enum [MSLanguageId](../../aspose.font.ttftables/ttfnametable.mslanguageid) | Enumeración de identificadores de idioma de la plataforma Microsoft. |
| enum [MSPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.msplatformspecificid) | Representa la enumeración PlatformSpecificId de la plataforma Microsoft. |
| enum [NameId](../../aspose.font.ttftables/ttfnametable.nameid) | Representa NameId. |
| class [NameRecord](../../aspose.font.ttftables/ttfnametable.namerecord) | Representa la estructura NameRecord de la tabla 'name' |
| enum [PlatformId](../../aspose.font.ttftables/ttfnametable.platformid) | Representa la enumeración PlatformId. |
| enum [UnicodePlatformSpecificId](../../aspose.font.ttftables/ttfnametable.unicodeplatformspecificid) | Representa la enumeración unicode específica de la plataforma. |

### Ver también

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


