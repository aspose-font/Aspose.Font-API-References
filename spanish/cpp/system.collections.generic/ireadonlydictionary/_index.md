---
title: "Clase System::Collections::Generic::IReadOnlyDictionary"
linktitle: "IReadOnlyDictionary"
second_title: "Aspose.Font para C++"
description: "Clase System::Collections::Generic::IReadOnlyDictionary. Interfaz para contenedores similares a diccionarios de solo lectura. Los objetos de esta clase solo deben asignarse usando la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 2900
url: /es/cpp/system.collections.generic/ireadonlydictionary/
---
## IReadOnlyDictionary class


Interfaz para contenedores similares a diccionarios de solo lectura. Los objetos de esta clase solo deben asignarse usando la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use ese puntero para pasarlo a funciones como argumento.

```cpp
template<typename TKey,typename TValue>class IReadOnlyDictionary : public System::Collections::Generic::IReadOnlyCollection<KeyValuePair<TKey, TValue>>
```


| Parámetro | Descripción |
| --- | --- |
| TKey | Tipo de clave. |
| TValue | Tipo de valor. |
## Métodos

| Método | Descripción |
| --- | --- |
| virtual [ContainsKey](./containskey/)(const TKey\&) const | Información RTTI. |
| virtual [idx_get](./idx_get/)(const TKey\&) const | Función getter. |
| virtual [TryGetValue](./trygetvalue/)(const TKey\&, TValue\&) const | Busca el valor y lo recupera si se encuentra. |

## Ver también

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
