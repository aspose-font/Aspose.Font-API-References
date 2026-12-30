---
title: "Método System::IO::Directory::EnumerateFiles"
linktitle: "EnumerateFiles"
second_title: "Aspose.Font para C++"
description: "Método System::IO::Directory::EnumerateFiles. Busca los archivos que cumplen con los criterios de búsqueda especificados, ya sea en el directorio especificado o en todo el árbol de directorios raíz del directorio especificado en C++."
type: docs
weight: 400
url: /es/cpp/system.io/directory/enumeratefiles/
---
## Directory::EnumerateFiles method


Busca los archivos que cumplen con los criterios de búsqueda especificados, ya sea en el directorio especificado o en todo el árbol de directorios con raíz en el directorio especificado.

```cpp
static StringEnumerablePtr System::IO::Directory::EnumerateFiles(const String &path, const String &searchPattern=u"*", SearchOption searchOption=SearchOption::TopDirectoryOnly)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| path | const String\& | Ruta completa o relativa al directorio donde buscar |
| searchPattern | const String\& | El patrón de nombre de los archivos a buscar |
| searchOption | SearchOption | Especifica si la búsqueda debe realizarse solo en el directorio especificado o en todo el árbol de directorios raíz del directorio especificado |

### ReturnValue

La colección enumerable de rutas completas de los archivos encontrados cuyos nombres coinciden con **searchPattern**

## Ver también

* Typedef [StringEnumerablePtr](../stringenumerableptr/)
* Class [String](../../../system/string/)
* Enum [SearchOption](../../searchoption/)
* Class [Directory](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
