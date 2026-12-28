---
title: "TtfNameTable.AddName"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método TtfNameTable. Añade una entrada a la tabla. La categoría de datos de cadena a añadir se especifica mediante el parámetro name"
type: docs
weight: 20
url: /es/net/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable.AddName method

Añade una entrada a la tabla. La categoría de datos de cadena a añadir se especifica mediante el parámetro *name*.

```csharp
public void AddName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, 
    string name)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nameId | NameId | Identificador de nombre, categoría de cadena lógica, especificado por la enumeración [`NameId`](../../ttfnametable.nameid/) |
| platformId | PlatformId | Identificador de plataforma |
| platformSpecificId | Int32 | Identificador de codificación específica de la plataforma. Por favor, use un valor de una de las siguientes enumeraciones: [`UnicodePlatformSpecificId`](../../ttfnametable.unicodeplatformspecificid/), [`MacPlatformSpecificId`](../../ttfnametable.macplatformspecificid/), [`MSPlatformSpecificId`](../../ttfnametable.msplatformspecificid/). La enumeración a utilizar se define por el contexto (parámetro *platformId*) |
| languageId | Int32 | Identificador de idioma. Por favor, use un valor de las enumeraciones [`MSLanguageId`](../../ttfnametable.mslanguageid/) o [`MacLanguageId`](../../ttfnametable.maclanguageid/) según el contexto, definido por el parámetro *platformId*. |
| name | String | Datos de cadena reales |

### Ver también

* enum [NameId](../../ttfnametable.nameid/)
* enum [PlatformId](../../ttfnametable.platformid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


