---
title: "clase System::Threading::CountdownEvent"
linktitle: "CountdownEvent"
second_title: "Aspose.Font para C++"
description: "clase System::Threading::CountdownEvent. Bloquea a los esperadores hasta que su contador llegue a cero. Los objetos de esta clase solo deben ser asignados usando System::MakeObject() en C++."
type: docs
weight: 600
url: /es/cpp/system.threading/countdownevent/
---
## CountdownEvent class


Bloquea a los esperadores hasta que su contador llegue a cero. Los objetos de esta clase solo deben ser asignados usando [System::MakeObject()](../../system/makeobject/).

```cpp
class CountdownEvent : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| [AddCount](./addcount/)() | Incrementa el contador; no permitido mientras el contador sea cero. |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | Contador actual. |
| [get_InitialCount](./get_initialcount/)() const | Contador inicial suministrado en la construcción. |
| [get_IsSet](./get_isset/)() const | Verdadero si el contador es cero. |
| [Reset](./reset/)() | Restablece el contador a initialCount. No permitido mientras existan esperadores. |
| [Signal](./signal/)() | Decrementa el contador; establece el evento interno cuando llega a 0. Lanza System::InvalidOperationException si ya es cero. |
| [SignalAndCheck](./signalandcheck/)() | Señala y, si el contador llega a cero, devuelve verdadero. |
| [Wait](./wait/)(int) | Bloquea hasta que el contador llegue a cero o expire el tiempo de espera. |
| [Wait](./wait/)() | Bloquea indefinidamente hasta que el contador llegue a cero. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
