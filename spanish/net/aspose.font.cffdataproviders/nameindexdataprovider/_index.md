---
title: "Clase NameIndexDataProvider"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.CffDataProviders.NameIndexDataProvider. Declara la funcionalidad para acceder a la estructura CFF Name INDEX."
type: docs
weight: 90
url: /es/net/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class

Declara funcionalidad para acceder a la estructura CFF Name INDEX.

```csharp
public abstract class NameIndexDataProvider : ICffIndexDataProvider
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| abstract [Count](../../aspose.font.cffdataproviders/nameindexdataprovider/count/) { get; } | El número de objetos en la estructura CFF INDEX. |
| abstract [Item](../../aspose.font.cffdataproviders/nameindexdataprovider/item/) { get; set; } | Obtiene/establece el nombre de fuente en el índice especificado. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| abstract [AddName](../../aspose.font.cffdataproviders/nameindexdataprovider/addname/)(string) | Agrega un nombre de fuente a la estructura Name INDEX. Use este método con precaución porque cada nombre de fuente en la estructura CFF Name INDEX debe tener una estructura DICT correspondiente en el índice Top DICT según la especificación CFF. |
| abstract [GetName](../../aspose.font.cffdataproviders/nameindexdataprovider/getname/)(int) | Obtiene el nombre de la fuente en el índice especificado. |
| abstract [GetRawBytes](../../aspose.font.cffdataproviders/nameindexdataprovider/getrawbytes/)() | Obtiene todos los bytes de la estructura CFF INDEX. |
| abstract [RemoveName](../../aspose.font.cffdataproviders/nameindexdataprovider/removename/)(int) | Elimina el nombre en el índice especificado. Use este método con precaución porque cada nombre de fuente en la estructura CFF Name INDEX debe tener una estructura DICT correspondiente en el índice Top DICT según la especificación CFF. |
| abstract [SetName](../../aspose.font.cffdataproviders/nameindexdataprovider/setname/)(string, int) | Establece el nombre de fuente en el índice especificado. |

### Ver también

* interface [ICffIndexDataProvider](../icffindexdataprovider/)
* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


