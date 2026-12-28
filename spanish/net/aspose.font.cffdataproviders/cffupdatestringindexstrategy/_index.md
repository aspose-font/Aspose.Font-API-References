---
title: "Enumeración CffUpdateStringIndexStrategy"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Aspose.Font.CffDataProviders.CffUpdateStringIndexStrategy enum. Especifica cómo agregar cadenas al almacenamiento CFF String INDEX. Cuando intentamos agregar una cadena al CFF String INDEX puede haber una situación en la que esa cadena ya esté presente en String INDEX. Usando la opción SearchForDuplicates podemos forzar la búsqueda en String INDEX para detectar si la cadena ya está presente o no. Este enfoque ahorra espacio en la estructura String INDEX pero requiere más tiempo para agregar la cadena."
type: docs
weight: 70
url: /es/net/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enumeration

Especifica cómo agregar cadenas al almacenamiento CFF String INDEX. Cuando intentamos añadir una cadena al CFF String INDEX, puede haber una situación en la que esa cadena ya esté presente en el String INDEX. Usando la opción SearchForDuplicates podemos forzar la búsqueda en el String INDEX para detectar si la cadena ya está presente o no. Este enfoque ahorra espacio en la estructura String INDEX, pero requiere más tiempo para agregar la cadena.

```csharp
public enum CffUpdateStringIndexStrategy
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| SearchForDuplicates | `0` | Especifica que la búsqueda de la cadena a agregar debe realizarse en la estructura String INDEX para evitar agregar duplicados. |
| AddStringAsIs | `1` | Especifica que no se deben realizar comprobaciones de duplicados al agregar una cadena. Este enfoque funciona más rápido, pero puede resultar en un uso ineficiente de la memoria para String INDEX. |

### Ver también

* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


