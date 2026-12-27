---
title: "System::Collections::Generic::IReadOnlyList class"
linktitle: "IReadOnlyList"
second_title: "Aspose.Font para C++"
description: "System::Collections::Generic::IReadOnlyList class. Interfaz de contenedor indexado de solo lectura de elementos. Los objetos de esta clase solo deben asignarse mediante la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use este puntero para pasarla a funciones como argumento en C++."
type: docs
weight: 3000
url: /es/cpp/system.collections.generic/ireadonlylist/
---
## IReadOnlyList class


Interfaz de contenedor indexado de solo lectura de elementos. Los objetos de esta clase solo deben asignarse mediante la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use este puntero para pasarla a funciones como argumento.

```cpp
template<typename T>class IReadOnlyList : public System::Collections::Generic::IReadOnlyCollection<T>
```


| Parámetro | Descripción |
| --- | --- |
| T | Tipo de elemento. |
## Métodos

| Método | Descripción |
| --- | --- |
| virtual [idx_get](./idx_get/)(int32_t) const | Obtiene el elemento en el índice especificado. |
## Typedefs

| Definición de tipo | Descripción |
| --- | --- |
| [BaseType](./basetype/) | Información RTTI. |
| [ThisType](./thistype/) | Este tipo. |
| [ValueType](./valuetype/) | Tipo de valor. |

## Ver también

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
