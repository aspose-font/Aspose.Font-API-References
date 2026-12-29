---
title: "Aspose.Font.CffDataProviders"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "El espacio de nombres Aspose.Font.CffDataProviders proporciona clases usadas para recuperar y actualizar datos de varias estructuras CFF"
type: docs
weight: 30
url: /es/net/aspose.font.cffdataproviders/
---
El espacio de nombres **Aspose.Font.CffDataProviders** proporciona clases usadas para recuperar y actualizar datos de varias estructuras CFF.

## Clases

| Clase | Descripción |
| --- | --- |
| [NameIndexDataProvider](./nameindexdataprovider/) | Declara funcionalidad para acceder a la estructura CFF Name INDEX. |
| [PrivateDictDataProvider](./privatedictdataprovider/) | Declara funcionalidad para leer/actualizar la estructura CFF Private DICT. |
| [StringIndexDataProvider](./stringindexdataprovider/) | Declara funcionalidad para acceder a la estructura CFF String INDEX. |
| [TopDictDataProvider](./topdictdataprovider/) | Declara funcionalidad para leer/actualizar la estructura CFF Top DICT. |
## Interfaces

| Interfaz | Descripción |
| --- | --- |
| [ICffIndexDataProvider](./icffindexdataprovider/) | Interfaz básica para acceder a estructuras INDEX de fuentes CFF. |
## Enumeración

| Enumeración | Descripción |
| --- | --- |
| [CffIndexProviderType](./cffindexprovidertype/) | Especifica las estructuras INDEX compatibles con la familia de interfaces del proveedor de índices. |
| [CffUpdateStringIndexStrategy](./cffupdatestringindexstrategy/) | Especifica cómo agregar cadenas al almacenamiento CFF String INDEX. Cuando intentamos añadir una cadena al CFF String INDEX, puede haber una situación en la que esa cadena ya esté presente en el String INDEX. Usando la opción SearchForDuplicates podemos forzar la búsqueda en el String INDEX para detectar si la cadena ya está presente o no. Este enfoque ahorra espacio en la estructura String INDEX, pero requiere más tiempo para agregar la cadena. |


