---
title: "Clase System::Diagnostics::TraceListenerCollection"
linktitle: "TraceListenerCollection"
second_title: "Aspose.Font para C++"
description: "Clase System::Diagnostics::TraceListenerCollection. Proporciona una lista de objetos TraceListener. Los objetos de esta clase solo deben asignarse mediante la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use este puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 900
url: /es/cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


Proporciona una lista de objetos [TraceListener](../tracelistener/). Los objetos de esta clase solo deben asignarse mediante la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use este puntero para pasarlo a funciones como argumento.

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | Añade un listener al final de la lista. |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | Añade una matriz de listeners al final de la lista. |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | Añade el contenido de otra colección de listeners al final de la lista. |
| [AddRange](./addrange/)(IEnumerablePtr) | Datos RTTI. |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | Establece el listener en la posición especificada. |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | Inserta el listener en la posición especificada. |
| [TraceListenerCollection](./tracelistenercollection/)() | Construye una colección vacía. |
## Ver también

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
