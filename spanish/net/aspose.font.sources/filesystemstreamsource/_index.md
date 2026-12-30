---
title: "Clase FileSystemStreamSource"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Sources.FileSystemStreamSource. Representa una fuente de flujo basada en el sistema de archivos"
type: docs
weight: 760
url: /es/net/aspose.font.sources/filesystemstreamsource/
---
## FileSystemStreamSource class

Representa una fuente de flujo basada en el sistema de archivos.

```csharp
public class FileSystemStreamSource : StreamSource
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [FileSystemStreamSource](filesystemstreamsource/)(string) | Inicializa un nuevo objeto `FileSystemStreamSource`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [FileName](../../aspose.font.sources/filesystemstreamsource/filename/) { get; set; } | Obtiene o establece el nombre del archivo. |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Obtiene o establece el desplazamiento dentro de la fuente. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Clone](../../aspose.font.sources/filesystemstreamsource/clone/)() | Clona el objeto FileSystemStreamSource. |
| override [GetFontStream](../../aspose.font.sources/filesystemstreamsource/getfontstream/)() | Devuelve el flujo del archivo de fuente. No olvides cerrar el flujo después de usarlo. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Los herederos pueden impedir que el flujo se cierre. Devuelve true si la fuente de flujo desea que el flujo se cierre después de su uso. De lo contrario, devuelve false. |

### Ver también

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


