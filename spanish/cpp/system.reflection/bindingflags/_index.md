---
title: "enumeración System::Reflection::BindingFlags"
linktitle: "BindingFlags"
second_title: "Aspose.Font para C++"
description: "enumeración System::Reflection::BindingFlags. Define los miembros y los modos de búsqueda de tipos y enlaces en C++."
type: docs
weight: 1200
url: /es/cpp/system.reflection/bindingflags/
---
## BindingFlags enum


Define miembros y modos de búsqueda y enlaces de tipos.

```cpp
enum class BindingFlags
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| Default | 0 | Sin opciones especiales. |
| IgnoreCase | 1 | Ignorar mayúsculas y minúsculas del nombre al buscar el elemento. |
| DeclaredOnly | 2 | Solo buscar miembros declarados en el tipo y no en los tipos base. |
| Instance | 4 | Examinar los miembros de instancia. |
| Estático | 8 | Examinar los miembros estáticos. |
| Público | 16 | Examinar los miembros públicos. |
| NonPublic | 32 | Examinar los miembros no públicos. |
| FlattenHierarchy | 64 | Examinar los miembros estáticos públicos y protegidos del tipo base. |
| InvokeMethod | 256 | Invoca el método. |
| CreateInstance | 512 | Crea una instancia del tipo reflejado. |
| GetField | 1024 | Obtiene el valor del campo. |
| SetField | 2048 | Establece el valor del campo. |
| GetProperty | 4096 | Obtiene el valor de la propiedad. |
| SetProperty | 8192 | Establece el valor de la propiedad. |
| PutDispProperty | 16384 | Establece la propiedad COM. |
| PutRefDispProperty | 32768 | Establece la propiedad de referencia COM. |
| ExactBinding | 65536 | El enlace de tipo debe ser exacto, sin ningún cambio de tipo. |
| SuppressChangeType | 131072 | No soportado. |
| OptionalParamBinding | 262144 | Selecciona la sobrecarga según la cantidad de argumentos. |
| IgnoreReturn | 16777216 | Ignora el valor de retorno de la interoperabilidad COM. |

## Ver también

* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
