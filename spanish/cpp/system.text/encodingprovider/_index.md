---
title: "Clase System::Text::EncodingProvider"
linktitle: "EncodingProvider"
second_title: "Aspose.Font para C++"
description: "Clase System::Text::EncodingProvider. Representa una clase base para proveedores de codificación que suministran información de codificación de caracteres en C++."
type: docs
weight: 2100
url: /es/cpp/system.text/encodingprovider/
---
## EncodingProvider class


Representa una clase base para proveedores de codificación que suministran información de codificación de caracteres.

```cpp
class EncodingProvider : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [GetEncoding](./getencoding/)(const String\&) | Obtiene la codificación asociada con el nombre especificado. |
| virtual [GetEncoding](./getencoding/)(int) | Obtiene la codificación asociada con el identificador de página de códigos especificado. |
## Observaciones


Las clases derivadas sobrescriben los métodos GetEncoding para proporcionar soporte a codificaciones de caracteres específicas o para sobrescribir el comportamiento de resolución de codificación predeterminado del sistema.
## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
