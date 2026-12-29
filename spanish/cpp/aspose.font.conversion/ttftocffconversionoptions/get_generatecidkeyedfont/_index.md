---
title: "Aspose::Font::Conversion::TtfToCffConversionOptions::get_GenerateCIDKeyedFont method"
linktitle: "get_GenerateCIDKeyedFont"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Conversion::TtfToCffConversionOptions::get_GenerateCIDKeyedFont method. Especifica si se debe generar una fuente CFF con CID al convertir una fuente TrueType a CFF. Si es true, se genera una fuente CFF con CID, permitiendo preservar hasta 65,535 glifos de la fuente TrueType original, pero sin información de codificación. Si es false, se genera una fuente CFF regular, permitiendo preservar la información de codificación, pero limitando el número de glifos codificados a 255. El valor predeterminado es true en C++."
type: docs
weight: 300
url: /es/cpp/aspose.font.conversion/ttftocffconversionoptions/get_generatecidkeyedfont/
---
## TtfToCffConversionOptions::get_GenerateCIDKeyedFont method


Especifica si se debe generar una fuente CID-keyed CFF al convertir una fuente TrueType a CFF. Si **true**

, se genera una fuente CID-keyed CFF, permitiendo que se conserven hasta 65,535 glifos de la fuente TrueType original, pero sin información de codificación. Si **false**

, se genera una fuente CFF regular, permitiendo que se conserve la información de codificación, pero limitando el número de glifos codificados a 255. El valor predeterminado es true.

```cpp
bool Aspose::Font::Conversion::TtfToCffConversionOptions::get_GenerateCIDKeyedFont() const
```

## Ver también

* Class [TtfToCffConversionOptions](../)
* Namespace [Aspose::Font::Conversion](../../)
* Library [Aspose.Font for C++](../../../)
