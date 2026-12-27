---
title: "System::IO::FileMode enumeración"
linktitle: "FileMode"
second_title: "Aspose.Font para C++"
description: "System::IO::FileMode enumeración. Especifica cómo debe abrirse un archivo en C++."
type: docs
weight: 3100
url: /es/cpp/system.io/filemode/
---
## FileMode enum


Especifica cómo se debe abrir un archivo.

```cpp
enum class FileMode
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| CreateNew | 1 | Crea un archivo nuevo. Si el archivo ya existe, se lanza una excepción. |
| Create | 2 | Crea un archivo nuevo. Si el archivo ya existe, se sobrescribe. |
| Open | 3 | Abre un archivo existente. Si el archivo no existe, se lanza una excepción. |
| OpenOrCreate | 4 | Abra un archivo existente o cree uno nuevo si no existe. |
| Truncar | 5 | Abra un archivo existente y trúnquelo para que quede vacío. Si el archivo no existe, se lanza una excepción. |
| Añadir | 6 | Abra un archivo existente y búsquese hasta el final del mismo o cree uno nuevo si no existe. |

## Ver también

* Namespace [System::IO](../)
* Library [Aspose.Font for C++](../../)
