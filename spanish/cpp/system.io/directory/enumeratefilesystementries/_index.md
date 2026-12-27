---
title: "System::IO::Directory::EnumerateFileSystemEntries método"
linktitle: "EnumerateFileSystemEntries"
second_title: "Aspose.Font para C++"
description: "System::IO::Directory::EnumerateFileSystemEntries método. Busca los archivos y directorios que cumplen con los criterios de búsqueda especificados, ya sea en el directorio especificado o en todo el árbol de directorios cuyo raíz es el directorio especificado en C++."
type: docs
weight: 500
url: /es/cpp/system.io/directory/enumeratefilesystementries/
---
## Directory::EnumerateFileSystemEntries method


Busca los archivos y directorios que cumplen con los criterios de búsqueda especificados, ya sea en el directorio especificado o en todo el árbol de directorios con raíz en el directorio especificado.

```cpp
static StringEnumerablePtr System::IO::Directory::EnumerateFileSystemEntries(const String &path, const String &searchPattern=u"*", SearchOption searchOption=SearchOption::TopDirectoryOnly)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| path | const String\& | Ruta completa o relativa al directorio donde buscar |
| searchPattern | const String\& | El patrón de nombre de los archivos y directorios a buscar |
| searchOption | SearchOption | Especifica si la búsqueda debe realizarse solo en el directorio especificado o en todo el árbol de directorios raíz del directorio especificado |

### ReturnValue

La colección enumerable de rutas completas de los archivos y directorios encontrados cuyos nombres coinciden con **searchPattern**

## Ver también

* Typedef [StringEnumerablePtr](../stringenumerableptr/)
* Class [String](../../../system/string/)
* Enum [SearchOption](../../searchoption/)
* Class [Directory](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
