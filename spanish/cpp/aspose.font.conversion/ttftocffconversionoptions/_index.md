---
title: "Clase Aspose::Font::Conversion::TtfToCffConversionOptions"
linktitle: "TtfToCffConversionOptions"
second_title: "Aspose.Font para C++"
description: "Clase Aspose::Font::Conversion::TtfToCffConversionOptions. Representa opciones para convertir una fuente TrueType al formato CFF en C++."
type: docs
weight: 300
url: /es/cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


Representa opciones para convertir una fuente TrueType al formato CFF.

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | Especifica el nombre de la fuente CFF creada al convertir una fuente TrueType a CFF. Si está vacío, se utiliza el nombre de la fuente TrueType original. |
| [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | Especifica si se debe generar una fuente CFF con clave CID al convertir una fuente TrueType a CFF. Si **true**, se genera una fuente CFF con clave CID, lo que permite preservar hasta 65,535 glifos de la fuente TrueType original, pero sin información de codificación. Si **false**, se genera una fuente CFF regular, lo que permite preservar la información de codificación, pero limitando el número de glifos codificados a 255. El valor predeterminado es true. |
| [get_Ordering](./get_ordering/)() const | Especifica el componente Ordering del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. Este valor se usa solo cuando [GenerateCIDKeyedFont](../) está configurado a **true**. El valor predeterminado es "Identity". |
| [get_Registry](./get_registry/)() const | Especifica el componente Registry del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. Este valor se usa solo cuando [GenerateCIDKeyedFont](../) está configurado a **true**. El valor predeterminado es "Adobe". |
| [get_Supplement](./get_supplement/)() const | Especifica el componente Supplement del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. Este valor se usa solo cuando [GenerateCIDKeyedFont](../) está configurado a **true**. El valor predeterminado es 0. |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | Estrategia utilizada para actualizar cadenas en la estructura CFF String INDEX al convertir una fuente de TTF a formato CFF. La opción [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) se usa por defecto. |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | Especifica el nombre de la fuente CFF creada al convertir una fuente TrueType a CFF. Si está vacío, se utiliza el nombre de la fuente TrueType original. |
| [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | Especifica si se debe generar una fuente CFF con clave CID al convertir una fuente TrueType a CFF. Si **true**, se genera una fuente CFF con clave CID, lo que permite preservar hasta 65,535 glifos de la fuente TrueType original, pero sin información de codificación. Si **false**, se genera una fuente CFF regular, lo que permite preservar la información de codificación, pero limitando el número de glifos codificados a 255. El valor predeterminado es true. |
| [set_Ordering](./set_ordering/)(const System::String\&) | Especifica el componente Ordering del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. Este valor se usa solo cuando [GenerateCIDKeyedFont](../) está configurado a **true**. El valor predeterminado es "Identity". |
| [set_Registry](./set_registry/)(const System::String\&) | Especifica el componente Registry del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. Este valor se usa solo cuando [GenerateCIDKeyedFont](../) está configurado a **true**. El valor predeterminado es "Adobe". |
| [set_Supplement](./set_supplement/)(int32_t) | Especifica el componente Supplement del operador ROS (Registry, Ordering, Supplement) para la fuente CFF con clave CID generada. Este valor se usa solo cuando [GenerateCIDKeyedFont](../) está configurado a **true**. El valor predeterminado es 0. |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | Estrategia utilizada para actualizar cadenas en la estructura CFF String INDEX al convertir una fuente de TTF a formato CFF. La opción [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) se usa por defecto. |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## Ver también

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
