---
title: "TtfNameTable.UpdateName"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método TtfNameTable. Actualiza el nombre en los registros que están relacionados con la combinación especificada de plataforma compuesta por platformId y platformSpecificId, categoría nameId y idioma languageId"
type: docs
weight: 90
url: /es/net/aspose.font.ttftables/ttfnametable/updatename/
---
## TtfNameTable.UpdateName method

Actualiza el nombre en el(los) registro(s) que están relacionados con la plataforma especificada (combinación de platformId y platformSpecificId), la categoría (nameId) y el idioma (languageId).

```csharp
public void UpdateName(PlatformId platformId, ushort platformSpecificId, NameId nameId, 
    ushort languageId, string newName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| platformId | PlatformId | Identificador de plataforma |
| platformSpecificId | UInt16 | Identificador de codificación específico de la plataforma |
| nameId | NameId | Identificador de nombre, categoría de cadena lógica, especificado por la enumeración [`NameId`](../../ttfnametable.nameid/) |
| languageId | UInt16 | Identificador de idioma |
| newName | String | Nuevo nombre o nuevos datos de cadena |

### Ver también

* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


