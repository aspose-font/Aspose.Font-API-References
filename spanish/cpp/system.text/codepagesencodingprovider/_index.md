---
title: "Clase System::Text::CodePagesEncodingProvider"
linktitle: "CodePagesEncodingProvider"
second_title: "Aspose.Font para C++"
description: "Clase System::Text::CodePagesEncodingProvider. Representa un proveedor de codificaciones que suministra codificaciones para páginas de códigos específicas en C++."
type: docs
weight: 200
url: /es/cpp/system.text/codepagesencodingprovider/
---
## CodePagesEncodingProvider class


Representa un proveedor de codificaciones que suministra codificaciones para páginas de códigos específicas.

```cpp
class CodePagesEncodingProvider : public System::Text::EncodingProvider
```

## Métodos

| Método | Descripción |
| --- | --- |
| static [get_Instance](./get_instance/)() | Obtiene la instancia singleton del [CodePagesEncodingProvider](./). |
| [GetEncoding](./getencoding/)(const String\&) override | Obtiene la codificación asociada con el nombre especificado. |
| [GetEncoding](./getencoding/)(int) override | Obtiene la codificación asociada con el identificador de página de códigos especificado. |
## Observaciones


Esta clase se usa típicamente para registrar y obtener codificaciones para las páginas de códigos de [Windows](../../system.windows/) (p. ej., Windows-1252, ISO-8859-1) que no son compatibles por defecto en la clase estándar [Encoding](../encoding/) y que de otro modo solo están disponibles en el .NET Framework de escritorio.
## Ver también

* Class [EncodingProvider](../encodingprovider/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
