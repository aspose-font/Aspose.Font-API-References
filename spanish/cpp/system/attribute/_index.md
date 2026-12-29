---
title: "Clase System::Attribute"
linktitle: "Attribute"
second_title: "Aspose.Font para C++"
description: "Clase System::Attribute. Una clase base para atributos personalizados. Los objetos de esta clase solo deben asignarse mediante la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallos de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarla a funciones como argumento en C++."
type: docs
weight: 600
url: /es/cpp/system/attribute/
---
## Attribute class


Una clase base para atributos personalizados. Los objetos de esta clase solo deben asignarse mediante la función [System::MakeObject()](../makeobject/). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallos de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../smartptr/) y use ese puntero para pasarla a funciones como argumento.

```cpp
class Attribute : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| static [GetCustomAttribute](./getcustomattribute/)(const TypeInfo\&, const TypeInfo\&) | Devuelve un atributo personalizado de un tipo especificado aplicado al tipo especificado. |
| static [GetCustomAttributes](./getcustomattributes/)(const TypeInfo\&) | Devuelve todos los atributos personalizados aplicados al tipo especificado. |
## Ver también

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
