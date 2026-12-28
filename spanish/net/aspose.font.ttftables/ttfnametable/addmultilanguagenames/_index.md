---
title: "TtfNameTable.AddMultiLanguageNames"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método TtfNameTable. Extrae todas las cadenas multilingües del objeto mlNames pasado y crea la estructura NameRecord correspondiente para cada cadena extraída usando los parámetros pasados platformId, platformSpecificId y nameId. El valor del campo languageID se extrae del objeto mlNames. El registro recién creado se agrega a la tabla. Si se encuentra un registro que coincide con el recién creado por los campos platformID, platformSpecificID, nameID y langugeId, entonces el registro nuevo no se añadirá y solo se actualizarán los datos de cadena del registro existente."
type: docs
weight: 10
url: /es/net/aspose.font.ttftables/ttfnametable/addmultilanguagenames/
---
## TtfNameTable.AddMultiLanguageNames method

Extrae todas las cadenas multilingües del objeto *mlNames* pasado y crea la estructura NameRecord correspondiente para cada cadena extraída usando los parámetros pasados *platformId*, *platformSpecificId* y *nameId*. El valor del campo languageID se extrae del objeto *mlNames*. El registro recién creado se añade a la tabla. Si se encuentra un registro que coincide con el recién creado por los campos platformID, platformSpecificID, nameID y langugeId, entonces el registro nuevo no se añadirá y solo se actualizarán los datos de cadena del registro existente.

```csharp
public void AddMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, 
    ushort platformSpecificId, NameId nameId)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| mlNames | MultiLanguageString | Cadena multilingüe |
| platformId | PlatformId | Identificador de plataforma |
| platformSpecificId | UInt16 | Identificador de codificación específico de la plataforma |
| nameId | NameId | Identificador de nombre, categoría de cadena lógica, especificado por la enumeración [`NameId`](../../ttfnametable.nameid/) |

### Ver también

* class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


