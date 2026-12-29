---
title: "Clase System::IAsyncResult"
linktitle: "IAsyncResult"
second_title: "Aspose.Font para C++"
description: "Clase System::IAsyncResult. Representa el estado de una operación asíncrona. Los objetos de esta clase solo deben ser asignados usando la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarla a funciones como argumento en C++."
type: docs
weight: 3400
url: /es/cpp/system/iasyncresult/
---
## IAsyncResult class


Representa el estado de una operación asíncrona. Los objetos de esta clase solo deben ser asignados usando la función [System::MakeObject()](../makeobject/). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../smartptr/) y use ese puntero para pasarla a funciones como argumento.

```cpp
class IAsyncResult : public virtual System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [get_AsyncState](./get_asyncstate/)() | Devuelve un objeto que contiene la información sobre la operación asíncrona. |
| virtual [get_AsyncWaitHandle](./get_asyncwaithandle/)() | Devuelve una instancia de WaitHandle que puede usarse para esperar la finalización de la operación asíncrona. |
| virtual [get_CompletedSynchronously](./get_completedsynchronously/)() | Devuelve un valor que indica si la operación asíncrona se completó de forma sincrónica. |
| virtual [get_IsCompleted](./get_iscompleted/)() | Devuelve un valor que indica si la operación asíncrona ha finalizado. |
| virtual [~IAsyncResult](./~iasyncresult/)() | Destructor. |
## Typedefs

| Definición de tipo | Descripción |
| --- | --- |
| [smart_ptr](./smart_ptr/) | Puntero compartido a [IAsyncResult](./). |
## Ver también

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
