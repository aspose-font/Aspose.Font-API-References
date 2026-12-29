---
title: "Clase System::Buffers::IBufferWriter"
linktitle: "IBufferWriter"
second_title: "Aspose.Font para C++"
description: "Clase System::Buffers::IBufferWriter. Representa un sumidero de datos, en el cual un consumidor puede escribir datos. Los objetos de esta clase solo deben asignarse mediante la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallos de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 400
url: /es/cpp/system.buffers/ibufferwriter/
---
## IBufferWriter class


Representa un sumidero de datos, en el cual un consumidor puede escribir datos. Los objetos de esta clase solo deben asignarse mediante la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallos de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use ese puntero para pasarlo a funciones como argumento.

```cpp
template<typename T>class IBufferWriter : public virtual System::Object
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo del elemento que mantiene el escritor. |
## Métodos

| Método | Descripción |
| --- | --- |
| virtual [Advance](./advance/)(int32_t) | Notifica a la implementación de [IBufferWriter](./) que se escribieron **count** elementos en la salida. |
| virtual [GetMemory](./getmemory/)(int32_t) | Devuelve un [Memory](../../system/memory/) que puede ser escrito y se garantiza que contiene al menos **sizeHint** elementos. |
| virtual [GetSpan](./getspan/)(int32_t) | Devuelve un [Span](../../system/span/) que puede ser escrito y se garantiza que contiene al menos **sizeHint** elementos. |

## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
