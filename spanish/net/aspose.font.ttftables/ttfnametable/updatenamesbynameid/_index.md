---
title: "TtfNameTable.UpdateNamesByNameId"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "TtfNameTable method. Selecciona todos los registros que están relacionados con la categoría de cadena lógica especificada por el parámetro nameId y actualiza los datos de cadena del campo name en esos registros. Los campos relacionados con la plataforma platformID, la codificación específica de la plataforma PlatformSpecific y el idioma Language ID no se ven afectados por este método. Sólo los datos de cadena del nombre se reemplazan por un nuevo nombre. Use este método con precaución porque reemplazará los nombres originales para todas las plataformas y idiomas relacionados con nameId. Puede generar conflictos en casos donde los nombres originales tenían valores diferentes, ya que la operación de reemplazo cambia todos esos valores por uno único. Y este nuevo valor puede presentar una inconsistencia lógica con algunas plataformas e idiomas. Este método es útil en casos donde el nombre original tiene una única representación para todas las plataformas e idiomas, por ejemplo cuando los datos de cadena del nombre están en idioma inglés."
type: docs
weight: 100
url: /es/net/aspose.font.ttftables/ttfnametable/updatenamesbynameid/
---
## TtfNameTable.UpdateNamesByNameId method

Selecciona todos los registros que están relacionados con la categoría lógica de cadena, especificada por el parámetro nameId, y actualiza el campo name (datos de cadena) en esos registros. Los campos relacionados con la plataforma (platformID, Platform-specific encoding ID) y el idioma (Language ID) no se ven afectados por este método. Solo los datos de cadena del nombre se reemplazan por un nuevo nombre. Use este método con precaución, ya que reemplazará los nombres originales para todas las plataformas e idiomas relacionados con nameId. Puede generar conflictos en casos donde los nombres originales tenían valores diferentes, porque la operación de reemplazo cambia todos esos valores por uno único nuevo. Y este nuevo valor puede presentar una inconsistencia lógica con algunas plataformas e idiomas. Este método es útil en casos donde el nombre original tiene una única representación para todas las plataformas e idiomas, por ejemplo, cuando los datos de cadena del nombre están en inglés.

```csharp
public void UpdateNamesByNameId(NameId nameId, string newName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nameId | NameId | Identificador de nombre, categoría de cadena lógica, especificado por la enumeración [`NameId`](../../ttfnametable.nameid/) |
| newName | String | Nuevo nombre o nuevos datos de cadena |

### Ver también

* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


