---
title: "Clase System::IEquatable"
linktitle: "IEquatable"
second_title: "Aspose.Font para C++"
description: "Clase System::IEquatable. Define un método que determina la igualdad de dos objetos. Los objetos de esta clase solo deben asignarse mediante la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallos de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarla a funciones como argumento en C++."
type: docs
weight: 4000
url: /es/cpp/system/iequatable/
---
## IEquatable class


Define un método que determina la igualdad de dos objetos. Los objetos de esta clase solo deben asignarse mediante la función [System::MakeObject()](../makeobject/). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallos de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../smartptr/) y use ese puntero para pasarla a funciones como argumento.

```cpp
template<typename T>class IEquatable : public virtual System::Object
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de los objetos comparados |
## Métodos

| Método | Descripción |
| --- | --- |
| virtual [Equals](./equals/)(T) | Determina si el objeto actual y el especificado son iguales. |

## Ver también

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
