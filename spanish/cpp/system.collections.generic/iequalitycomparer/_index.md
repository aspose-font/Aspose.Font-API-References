---
title: "Clase System::Collections::Generic::IEqualityComparer"
linktitle: "IEqualityComparer"
second_title: "Aspose.Font para C++"
description: "Clase System::Collections::Generic::IEqualityComparer. Interfaz que proporciona medios para comparar dos objetos por igualdad. Los objetos de esta clase solo deben asignarse usando la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use este puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 2500
url: /es/cpp/system.collections.generic/iequalitycomparer/
---
## IEqualityComparer class


Interfaz que proporciona medios para comparar dos objetos por igualdad. Los objetos de esta clase solo deben asignarse usando la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use este puntero para pasarlo a funciones como argumento.

```cpp
template<typename T>class IEqualityComparer : public virtual System::Object
```


| Parámetro | Descripción |
| --- | --- |
| T | Tipo que se compara. |
## Métodos

| Método | Descripción |
| --- | --- |
| virtual [Equals](./equals/)(T, T) const | Información RTTI. |
| virtual [GetHashCode](./gethashcode/)(T) const | Obtiene el código hash de algún objeto. |

## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
