---
title: "Clase System::Collections::Generic::IReadOnlyCollection"
linktitle: "IReadOnlyCollection"
second_title: "Aspose.Font para C++"
description: "Clase System::Collections::Generic::IReadOnlyCollection. Interfaz de colección de solo lectura de elementos. Los objetos de esta clase solo deben asignarse usando la función System::MakeObject() function. Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 2800
url: /es/cpp/system.collections.generic/ireadonlycollection/
---
## IReadOnlyCollection class


Interfaz de colección de solo lectura de elementos. Los objetos de esta clase solo deben asignarse usando la función [System::MakeObject()](../../system/makeobject/) function. Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use ese puntero para pasarlo a funciones como argumento.

```cpp
template<typename T>class IReadOnlyCollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [get_Count](./get_count/)() const | Obtiene el número de elementos en la colección. |
## Typedefs

| Definición de tipo | Descripción |
| --- | --- |
| [ThisType](./thistype/) | Nombre del tipo de colección. |
| [ValueType](./valuetype/) | Información RTTI. |

## Ver también

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
